# Signup Flow (Sequence Diagram)

The authoritative claim path — a cross-shard saga because a username and its account's email hash to different shards. This is the finalized view from [`../username-email-uniqueness-design.md`](../username-email-uniqueness-design.md) §8–§8.1.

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
        K->>XA: SET resv:username NX EX 300
        alt username reservation lost
            XA-->>K: nil → state=FAILED
            K-->>C: 409 username taken
        else username reserved
            K->>XB: SET resv:email NX EX 300
            alt email reservation lost
                XB-->>K: nil
                K->>XA: DEL username reservation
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
                        K->>DA: COMPENSATE: DELETE username_keys
                        K->>XA: DEL / K->>XB: DEL reservations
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

## Why this shape

- **Availability check (not shown)** is the fast advisory path — Bloom → cache → DB on the owning shard — and never writes or promises. The diagram above is the authoritative **claim**.
- **Reserve before durable write.** Redis `SET NX EX` for both keys happens before any `INSERT`, ordered cheap-to-expensive, so most conflicts cost nothing durable and the loser of a concurrent race is rejected in <1 ms. The TTL auto-releases abandoned names.
- **Compensation.** If the email insert conflicts *after* the username row has committed, the committed username row is deleted so the name is immediately free again.
- **Idempotency + janitor.** The `accounts` row is keyed by a UNIQUE `idempotency_key`, so retries replay the prior outcome rather than starting a second claim. A janitor reconciles any `PENDING` account past the reservation TTL against both shards:

  | Found on shard A | Found on shard B | Action |
  |---|---|---|
  | yes | yes | finish → `ACTIVE` (idempotent) |
  | yes | no | compensate (DELETE A), `FAILED` |
  | no | yes | compensate (DELETE B), `FAILED` |
  | no | no | `FAILED` |

- **Final authority.** Even if Redis is down or partitioned, the PostgreSQL `UNIQUE` constraint rejects the second writer with `23505`. Correctness depends on the DB alone.
