# Username & Email Uniqueness at 10B Accounts — System Design

**Status:** Final — technical review passed (review trail in `ai-history/conversation.html`)
**Scope:** A service that, during signup, answers "is this username/email available?" in milliseconds across ~10 billion accounts, and guarantees that no two accounts ever claim the same username or email — including under concurrent, cross-shard, and cross-region load.

---

## 1. Requirements

### Functional
- **Availability check** (read): given a username or email, return taken / available. Fast, advisory, used for live UX feedback.
- **Claim** (write): atomically reserve and then permanently register a username+email for a new account.
- Usernames and emails are **independent** uniqueness namespaces.

### Non-functional
- **Correctness is absolute:** a duplicate must *never* be committed, even if every cache lies.
- **Availability check latency:** p50 < 1 ms, p99 < 10 ms.
- **Scale:** 10¹⁰ accounts → 2×10¹⁰ unique keys.
- **No full-dataset-in-RAM:** the authoritative store stays on disk; only bounded, fixed-size structures live in memory.
- Multi-region, highly available, survives node/shard/region failure.

### Explicit non-goals
- Not a login/auth service (it only governs uniqueness at registration).
- Not a general user profile store.

---

## 2. Assumptions vs. calculated estimates

Everything in §3 is **derived** from these **assumptions**. Challenge the assumptions; the math follows linearly.

| # | Assumption | Value |
|---|---|---|
| A1 | Total accounts (given) | 10¹⁰ |
| A2 | Unique keys/account | 2 (username + email) → 2×10¹⁰ keys |
| A3 | Avg normalized username | 15 bytes |
| A4 | Avg normalized email | 30 bytes |
| A5 | Peak signup *sessions*/day (incl. abandoned) | 10M |
| A6 | Availability checks per session (debounced) | ~10 |
| A7 | Completed signups/day | 3M |
| A8 | Peak : average factor | ~10× |

---

## 3. Capacity estimates (calculated)

### 3.1 Traffic
- **Reads (checks):** 10M × 10 = **100M/day** → ~1,160 QPS avg → **~12k QPS peak** (A8).
- **Writes (claims):** 3M/day → ~35 QPS avg → **~350 QPS peak**.
- **~30:1 read-heavy.** The read path must be cheap; the write path can be strict and slightly slower.

### 3.2 Storage (authoritative DB)

Two independent key tables (`username_keys`, `email_keys`), 10¹⁰ rows each → **2×10¹⁰ rows**.

Uniqueness is enforced by a `UNIQUE` B-tree on the **normalized value** (indexing the actual string makes hash collisions moot). `key_hash` (128-bit truncated SHA-256) is **computed by the router for sharding only** and is not stored or separately indexed — this avoids a redundant hash index. (For reference, such a hash index would be 16 B × 2×10¹⁰ = **320 GB** of key bytes — the figure often quoted — but we don't pay it.)

Single-copy breakdown (PostgreSQL, ~28 B/tuple overhead folded in):

| Component | Per row | Rows | Size |
|---|---|---|---|
| Heap — username rows (norm 15 B + account_id 8 B + ts 8 B + overhead) | ~60 B | 10¹⁰ | ~600 GB |
| Heap — email rows (norm 30 B + 8 B + 8 B + overhead) | ~75 B | 10¹⁰ | ~750 GB |
| `UNIQUE(norm)` index — username (~15 B key + TID + overhead) | ~28 B | 10¹⁰ | ~280 GB |
| `UNIQUE(norm)` index — email (~30 B key + TID + overhead) | ~42 B | 10¹⁰ | ~420 GB |
| **Single logical copy** | | | **~2.05 TB** |

- **× 3 replicas** (1 leader + 2 standbys per shard): **~6.2 TB**.
- **+ WAL, index bloat, free-space map, backups (~30%)**: provision **~8 TB** of durable storage across the fleet.

(The raw-string floor is (15 + 30) × 10¹⁰ = **450 GB** — structure and replication are what take it to ~8 TB.)

### 3.3 Bloom filter memory (the fast path)
Bits/key = −ln(p)/(ln2)² ≈ −ln(p)/0.4805.

| Target FPR | bits/key | Size for 2×10¹⁰ keys |
|---|---|---|
| 1% | 9.6 | **24 GB** |
| 0.1% | 14.4 | **36 GB** |
| 0.01% | 19.2 | **48 GB** |

The **entire** taken-set fits in **24–48 GB RAM**, fixed-size regardless of QPS. A false positive costs one extra DB lookup — never a correctness bug. **Default: 0.1% → 36 GB**, partitioned ~1 GB/shard across ~40 shards.

### 3.4 Latency budget

| Layer | Latency | Resolves |
|---|---|---|
| Bloom filter (RAM) | 1–10 µs | "not present" → **available** (common case) |
| Redis (cache + reservations) | 0.3–1 ms | recently-seen / reserved |
| DB hash-index lookup (NVMe, warm) | 1–5 ms | Bloom false positives + confirmation |

Most checks are for novel names → Bloom answers in microseconds without touching Redis or the DB. p99 is set by the small fallthrough fraction.

---

## 4. Technology selection

| Concern | Choice | Why | Alternative (and why not default) |
|---|---|---|---|
| Authoritative store | **PostgreSQL, app-level sharded by `hash(key)`** | A key maps to exactly one shard, so a plain `UNIQUE` constraint on that shard is *globally* authoritative — no distributed transaction needed | **CockroachDB / YugabyteDB / Spanner**: cleaner multi-region story but every write pays consensus latency and ops cost; use if you want the DB to own sharding |
| Reservation + cache | **Redis Cluster** (`SET NX EX`) | Atomic single-key claim; TTL auto-releases abandoned reservations | ZooKeeper/etcd locks: higher latency, overkill per-signup |
| Bloom / membership | **RedisBloom** or in-process filter, partitioned per shard | Fixed-size negative-check accelerator | Scan DB every time: defeats the latency goal |
| Routing | **Stateless gateway** computing `hash(normalized_key) mod N` | Deterministic key→shard mapping, horizontally scalable | Directory service: adds a hop and a dependency |
| Churn (deletes/renames) | **Cuckoo filter** if churn is real; else Bloom + nightly rebuild | Bloom can't delete | — |

**Key architectural insight:** because each key deterministically hashes to one shard, **uniqueness never requires cross-shard coordination**. The expensive distributed-uniqueness problem is reduced to N independent local-uniqueness problems.

---

## 5. Data model

Normalization defines the uniqueness key. Store and index the normalized form; the router computes `hash(norm_value)` on the fly to pick the shard.

```sql
-- Key tables, each sharded by shard_id = hash(norm_value) % N (hash computed by router).
-- Username and email are separate namespaces → separate tables, and typically
-- different shards for the same account.

CREATE TABLE username_keys (
    norm_value  TEXT PRIMARY KEY,        -- normalized username; AUTHORITATIVE uniqueness
    account_id  BIGINT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE email_keys (
    norm_value  TEXT PRIMARY KEY,        -- normalized email; AUTHORITATIVE uniqueness
    account_id  BIGINT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Claim coordinator, DISTRIBUTED BY idempotency_key (hash(idempotency_key) % N).
-- A retry with the same key routes to the SAME shard and hits PRIMARY KEY(idempotency_key),
-- so it replays the prior outcome instead of starting a second claim. (Distributing by
-- account_id would NOT work: a retry would mint a new account_id, route elsewhere, and miss
-- the dedupe constraint.) account_id is a globally-unique id (e.g. Snowflake) minted once
-- when the PENDING row is created, and is the OWNERSHIP TOKEN that fences reservation
-- releases and compensating deletes (see §8.1).
CREATE TABLE accounts (
    idempotency_key UUID PRIMARY KEY,        -- distribution key; dedupes client retries
    account_id      BIGINT UNIQUE NOT NULL,  -- globally unique (Snowflake); ownership token
    username_norm   TEXT NOT NULL,
    email_norm      TEXT NOT NULL,
    state           TEXT NOT NULL,           -- PENDING | ACTIVE | FAILED
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

> **Sharding/idempotency consistency:** the three tables use different distribution keys on purpose — `username_keys` by `hash(username_norm)`, `email_keys` by `hash(email_norm)`, `accounts` by `hash(idempotency_key)`. The first two put each key on the one shard whose local `UNIQUE` is authoritative for it; the third guarantees a retried request always lands on the shard that can dedupe it. `account_id` links the key rows back to their claim and is the token that makes releases and compensations safe (below).

**Normalization rules (decide once, apply everywhere):**
- **Username:** Unicode NFKC + case-fold; optional homoglyph/confusable folding (`раypal` vs `paypal`).
- **Email:** lowercase the domain. Be deliberate about Gmail dot/plus folding — most systems should **not** collapse these (they are distinct deliverable addresses).
- The `UNIQUE` index is always on `norm_value`. The hash exists for even sharding and compact indexing.

**Reservation key (Redis):** `resv:username:{norm}` / `resv:email:{norm}` → **value = `account_id`** (the claim's ownership token), set with `NX EX 300`. The value is what makes release safe: a reservation is deleted only by a **compare-and-delete** that checks the stored value still equals this claim's `account_id` (a 3-line Lua `GET`+`DEL`-if-equal). Without that check, a slow release from an abandoned claim A could delete the reservation that claim B legitimately acquired after A's TTL expired.

---

## 6. Architecture

```mermaid
flowchart TB
    Client["Client / Signup UI"]

    subgraph Edge["Edge (stateless, multi-region)"]
        GW["API Gateway + rate limiter"]
        RT["Router: shard = hash(norm) mod N"]
    end

    COORD["Account coordinator<br/>accounts (distributed by idempotency_key)<br/>PK idempotency_key · account_id UNIQUE · state machine"]

    subgraph Fast["Fast path (bounded memory, per shard)"]
        BF["Bloom / Cuckoo filter partitions (~36 GB total)"]
        RC["Redis Cluster: cache + reservations (SET NX EX)"]
    end

    subgraph ShardA["Username shard A — leader + sync quorum"]
        DA["PostgreSQL · PK/UNIQUE(norm)"]
    end
    subgraph ShardB["Email shard B — leader + sync quorum"]
        DB1["PostgreSQL · PK/UNIQUE(norm)"]
    end

    Client --> GW --> RT
    RT -->|availability check| BF
    BF -->|"maybe present"| RC
    RC -->|miss| DA
    RT -->|claim| COORD
    COORD -->|reserve+insert username| RC --> DA
    COORD -->|reserve+insert email| RC --> DB1
    DA -. "CDC / logical decoding (post-commit)" .-> BF
    DB1 -. "CDC / logical decoding (post-commit)" .-> BF
```

**Request routing:** the router normalizes the key, hashes it, and maps to exactly one shard — and to that shard's Bloom partition, Redis slot, and DB leader. Username and email for the same account usually land on **different shards**; the `accounts` coordinator ties the two writes together (§8.1). Reads can hit any regional replica; **writes route to the shard's single leader**, which is what makes the local `UNIQUE` constraint a global guarantee.

**Searching without loading everything into memory:** availability is answered by (1) a fixed-size Bloom partition in RAM for the "definitely available" majority, then (2) a B-tree index lookup on disk for the rest. The ~8 TB authoritative dataset never needs to be resident; only the 36 GB filter and a hot cache do.

### 6.1 Bloom filter consistency (so a stale filter can't give a wrong answer)

A standard Bloom filter produces **no false negatives by construction** — once a key is added it always reports present. The only staleness risk is a key that is *committed but not yet reflected* in a particular filter replica. We contain it so it can never cause an incorrect result:

- **The filter is a deterministic projection of committed rows**, fed from each shard's **logical-decoding / CDC stream**. It is applied **post-commit** (after WAL is durable), so an aborted or rolled-back claim never enters the filter, and the filter is always rebuildable from the DB — never an authority of its own.
- **False positive ("maybe present") is harmless:** the read path always *confirms* a positive against cache/DB before reporting "taken," so an overfull or stale filter can never wrongly block a free name.
- **False "available" from propagation lag is advisory only:** a check routed to a replica whose filter lags by a few hundred ms may briefly say "available" for a just-committed name. This is bounded, and the **authoritative `UNIQUE` at claim time rejects the duplicate regardless** — the check never promises availability. To minimize it, route the availability check to the **owning shard** (same hash as the eventual claim), whose local filter is updated from its own commit stream.

Net: the Bloom filter only ever *shortcuts* work; correctness lives entirely in the DB `UNIQUE` constraint.

---

## 7. API flow

| Endpoint | Type | Authority | Behavior |
|---|---|---|---|
| `GET /availability?username=` | Read | Advisory | Bloom → cache → DB. Returns `available` / `taken`. **Never a promise.** |
| `POST /reservations` | Write | Soft (TTL) | Atomic Redis `SET NX EX 300`. Holds the name through multi-step signup. |
| `POST /accounts` | Write | **Authoritative** | DB `INSERT` with `UNIQUE`. The only true arbiter. |

Rule enforced in code: **availability is best-effort; the claim is truthful.** The UI must handle a late "that just got taken."

---

## 8. Signup sequence (uniqueness guarantee)

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Coordinator (accounts)
    participant XA as Redis A (username)
    participant DA as Postgres A (username)
    participant XB as Redis B (email)
    participant DB as Postgres B (email)

    Note over C,DB: Claim — cross-shard saga, authoritative
    C->>K: POST /accounts {username, email, idempotency_key}
    K->>K: INSERT accounts(state=PENDING, idempotency_key)
    alt idempotency_key already exists
        K-->>C: replay stored result (201/409) — no double claim
    else new request
        K->>XA: SET resv:username = account_id NX EX 300
        alt username reservation lost
            XA-->>K: nil → state=FAILED
            K-->>C: 409 username taken
        else username reserved
            K->>XB: SET resv:email = account_id NX EX 300
            alt email reservation lost
                XB-->>K: nil
                K->>XA: release resv:username (CAD owner==account_id)
                K->>K: state=FAILED
                K-->>C: 409 email taken
            else both reserved
                K->>DA: INSERT username_keys (UNIQUE)
                alt username conflict (23505)
                    DA-->>K: conflict → release both, state=FAILED
                    K-->>C: 409 username taken
                else username committed
                    K->>DB: INSERT email_keys (UNIQUE)
                    alt email conflict (23505)
                        DB-->>K: conflict
                        K->>DA: COMPENSATE DELETE username_keys WHERE account_id
                        K->>XA: release resv:username (CAD)
                        K->>XB: release resv:email (CAD)
                        K->>K: state=FAILED
                        K-->>C: 409 email taken
                    else both committed
                        K->>K: state=ACTIVE
                        Note over DA,DB: filters updated via CDC (post-commit)
                        K-->>C: 201 created
                    end
                end
            end
        end
    end
```

(Availability check — Phase 1 — is the fast advisory path: Bloom → cache → DB on the owning shard, exactly as in §6/§6.1. It never writes and never promises.)

**Why two write layers:**
- **Redis `SET NX`** — exactly one concurrent caller wins; the loser is rejected in <1 ms. The TTL auto-releases the name if signup is abandoned (also bounds reservation memory).
- **DB `UNIQUE`** — the final authority. Even if Redis is down, partitioned, or two nodes both think they won, the second `INSERT` fails with `23505`. **Correctness depends on the DB alone.**

**Critical ordering:** the Bloom filter is updated only from the **committed** CDC stream, never on reservation — so a failed/abandoned signup can't poison the filter with a name that's actually free.

### 8.1 Cross-shard claim: username succeeds, email fails

Because username and email hash to **different shards**, a claim is a distributed write. It is **not** a distributed transaction — it's a saga coordinated by the `accounts` record, ordered cheap-to-expensive so most failures cost nothing durable:

1. **Create `PENDING` account**, routed by `hash(idempotency_key)` and keyed by `PRIMARY KEY(idempotency_key)`, minting a globally-unique `account_id`. A retry of the same request routes to the same shard, hits the primary key, and **replays the prior outcome** instead of starting a second claim.
2. **Reserve both** (Redis `SET NX EX`, **value = `account_id`**) *before any durable write*. If either reservation is lost, release the one we hold and fail fast — nothing in the DB to undo.
3. **Insert username, then email**, each row carrying this claim's `account_id`. If the username insert conflicts, abort (no DB cleanup needed). If the **email insert conflicts after the username row is already committed**, run a **compensating delete scoped to this claim** — `DELETE FROM username_keys WHERE norm_value = $1 AND account_id = $2` — release both reservations, and mark the account `FAILED`. The username is immediately free again.

**Ownership fencing (why a late release can't corrupt another claim):** every reservation release and the compensating delete are **conditional on `account_id`**. A reservation is removed only by a compare-and-delete that the stored value still equals this claim's `account_id`; the compensating `DELETE` matches `account_id` in its `WHERE`. So if claim A's TTL lapsed and claim B then took the same username, A's late release or compensation is a no-op against B's reservation and B's row — A can only ever release or delete what it still owns.
4. On both commits, mark `ACTIVE`.

**Recovery for the unknown-outcome case** (e.g. the email insert times out — committed or not?): the account stays `PENDING`. A **janitor** sweeps `PENDING` accounts past the reservation TTL and reconciles against both shards by `account_id`:

| Found on shard A | Found on shard B | Action |
|---|---|---|
| yes | yes | finish → `ACTIVE` (idempotent) |
| yes | no | compensate (DELETE A), `FAILED` |
| no | yes | compensate (DELETE B), `FAILED` |
| no | no | `FAILED` |

**Idempotency throughout:** every retry carries the same `idempotency_key`, so re-driving the saga converges to one deterministic result — never two accounts, never an orphaned key. Compensation + janitor guarantee no half-registered state survives.

---

## 9. Correctness across shards and regions

### 9.1 Across shards
A key lives on exactly one shard, so its `UNIQUE` constraint is globally authoritative — no 2PC, no distributed lock for a *single* key. A *claim* spans two shards (username + email) and is handled by the saga + idempotency + janitor of §8.1. Resharding (changing N) is the only time keys move — use consistent hashing / range splits with dual-write during migration.

### 9.2 Single leader per shard — durability, failover, fencing
One leader per shard serializes all writes for its keyspace; that single serialization point is what makes the local `UNIQUE` a global guarantee. The risk with single-leader is losing acknowledged writes or splitting brain on failover. Mitigations:

- **Durability — synchronous quorum.** `synchronous_commit = on` with quorum `synchronous_standby_names` (e.g. `ANY 1 (s1, s2)`): a commit is acknowledged only after its WAL is persisted on a quorum of standbys. **No acknowledged write can be lost on failover**, because any promotable standby already holds it.
- **Failover — caught-up promotion only.** Patroni + a DCS (etcd/Consul) manage leadership. Only a standby at the synchronous WAL position is eligible for promotion, so the new leader continues from the exact acknowledged state; `UNIQUE` survives via the replicated WAL.
- **Fencing — no split-brain.** The leader holds a **TTL lease** in the DCS. A partitioned or demoted leader loses the lease and must **stop accepting writes** (self-demote / STONITH). A monotonic **leader epoch** is attached to writes; the router discovers the current leader+epoch from the DCS and any write carrying a **stale epoch is rejected**, so a zombie old leader cannot commit a duplicate.

### 9.3 Across regions
Each shard's leader lives in one region; writes route there. Sync-quorum standbys are **in-region** (low commit latency) plus a **cross-region standby** for DR:

- **Default — async cross-region standby:** zero added write latency, but a **full-region loss has a bounded RPO** (the async lag window). State this honestly; it's the usual trade.
- **Zero-RPO option — cross-region standby in the sync quorum:** no acknowledged-write loss even on region failure, at the cost of cross-region commit latency on every write.

Reads and the Bloom/cache fast path are served from regional replicas regardless; only authoritative writes pin to the leader region.

### 9.4 No clock dependence
Uniqueness relies only on the per-shard serialization point, never on wall-clock time — so clock skew across regions cannot produce a duplicate.

---

## 10. Database failures, retries, recovery

| Failure | Behavior | Mitigation |
|---|---|---|
| Shard leader crash | Writes to that shard pause | Sync-quorum standby + Patroni/DCS failover; only a caught-up standby is promoted; `UNIQUE` survives via replicated WAL (§9.2) |
| Zombie old leader (partition) | Risk of split-brain duplicate | DCS lease + monotonic leader epoch; stale-epoch writes rejected, old leader self-demotes (§9.2) |
| Partial cross-shard claim (one key committed, other fails/times out) | Half-registered account | Saga compensation (DELETE the committed key) + `PENDING` janitor reconcile by `account_id` (§8.1); idempotency key makes retry deterministic |
| Redis node down | Reservation layer degraded | **Fail safe:** skip reservation, go straight to DB `INSERT` — slower rejection but still correct. Never skip the DB constraint |
| Bloom partition lost | Fast path degraded | Fall through to cache/DB (correct, slower); rebuild filter from DB |
| Duplicate insert race | `23505` unique violation | Catch, release reservation, return 409 — expected, not an error |
| Transient write error | Client retries | **Idempotency:** `POST /accounts` carries an idempotency key; a retry of a committed insert returns the same 201, not a duplicate attempt |
| Region outage | Shard leaders in that region unavailable | Fail over leaders to a healthy region; replicas already hold the data |

**Retry policy:** exponential backoff with jitter on transient errors (timeouts, failover); **no retry** on `409`/`23505` (deterministic — the name is taken). Every claim is idempotent by key so retries are safe.

---

## 11. Bottlenecks & trade-offs

- **Hot shard:** popular name patterns can skew load. Hashing distributes keys evenly; add read replicas per shard for check-heavy traffic.
- **Enumeration abuse:** availability endpoints are scraped to discover accounts. Rate-limit per IP/session and consider uniform response timing so attackers can't distinguish Bloom-fast "available" from DB-slow "taken."
- **Bloom can't delete:** if accounts/usernames are freed, a plain Bloom reports them taken forever (safe but wasteful). Use a **cuckoo filter** (supports deletion, ~12–13 bits/key) or rebuild nightly.
- **Reservation TTL tuning:** too short → users lose their name mid-signup; too long → names held hostage. 5 min is a reasonable start; tie it to the email-verification window.
- **FPR vs. memory:** lower FPR = more RAM and fewer wasted DB lookups. 0.1% (36 GB) balances both; revisit if DB lookup cost dominates.
- **Reserved/blocklisted names** (`admin`, profanity, trademarks): check a small separate deny-set *before* the Bloom.

---

## 12. Summary

20B keys → a **36 GB Bloom filter** (bounded, in-RAM, fed post-commit via CDC so it only ever shortcuts work) absorbs the ~90% of peak ~12k QPS checks that are for novel names, in microseconds. Sharding by `hash(key)` turns per-key global uniqueness into **N independent local `UNIQUE` constraints** — no distributed transaction for a single key; the two-shard username+email claim is a **saga** with idempotency keys, compensation, and a reconciling janitor. A **Redis `SET NX` reservation** gives sub-millisecond rejection of concurrent claims and auto-releases abandoned ones; the **PostgreSQL `UNIQUE` index** — behind a single per-shard leader with **sync-quorum replication and DCS fencing** — is the one authoritative arbiter that makes a duplicate impossible even when every cache lies or a region fails over. Authoritative data (**~2 TB logical, ~8 TB replicated/provisioned**) stays on disk; only fixed-size, self-bounding structures live in memory.
