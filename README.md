# 10-Billion-Account Username & Email Uniqueness — System Design

A production-oriented design for checking username/email availability in **milliseconds across ~10 billion accounts**, while **guaranteeing** that no two accounts ever claim the same username or email — under concurrent, cross-shard, and cross-region load.

## Problem

During signup a service must answer two different questions:

1. **"Is this username/email available?"** — a high-volume, read-heavy, latency-sensitive check used for live UX feedback. It can be fast and approximate.
2. **"Claim this username+email for a new account."** — a write that must be **exactly correct**: a duplicate can never be committed, even if every cache is stale or a region fails over.

At 10¹⁰ accounts (2×10¹⁰ unique keys), the dataset is far too large to hold in memory, the race window between "looked free" and "committed" must be closed, and the fast path must stay in **bounded** memory.

## Solution in one paragraph

Shard by `hash(normalized_key)` so each key lives on exactly one shard — turning global uniqueness into **N independent local `UNIQUE` constraints** (no distributed transaction for a single key). A fixed-size **Bloom filter** (~36 GB for all 2×10¹⁰ keys at 0.1% FPR) answers the common "available" case in microseconds without touching disk; it is fed post-commit via CDC so it can only ever shortcut work. Concurrent claims are rejected in <1 ms by an atomic **Redis `SET NX` reservation**, and the **PostgreSQL `UNIQUE` index** — behind a single per-shard leader with synchronous-quorum replication and DCS fencing — is the one authoritative arbiter. Because a username and its email hash to different shards, the claim is a **saga** with idempotency keys, compensation, and a reconciling janitor.

## Key numbers (see the design doc for derivations)

| Metric | Value |
|---|---|
| Accounts / unique keys | 10¹⁰ / 2×10¹⁰ |
| Availability checks | ~100M/day → ~12k QPS peak |
| Claims (writes) | ~3M/day → ~350 QPS peak |
| Bloom filter (0.1% FPR) | **~36 GB**, fixed size |
| Authoritative storage | **~2 TB logical → ~8 TB replicated/provisioned** |
| Latency target | p50 < 1 ms, p99 < 10 ms |

## Architecture at a glance

- **Edge (stateless):** gateway + router computing `shard = hash(norm) mod N`.
- **Fast path (bounded memory):** Bloom/cuckoo filter partitions + Redis cache & reservations.
- **Authoritative store:** per-shard PostgreSQL, `UNIQUE(norm)`, single leader with sync-quorum replication.
- **Coordinator:** `accounts` table (distributed by `idempotency_key`, so retries dedupe on one shard) that drives the two-shard claim saga; `account_id` is the ownership token fencing releases and compensations.

Full diagrams: [`diagrams/architecture.md`](diagrams/architecture.md) and [`diagrams/signup-flow.md`](diagrams/signup-flow.md).

## Key engineering decisions

| Decision | Why | Main alternative |
|---|---|---|
| Shard by `hash(key)` | Per-key uniqueness becomes a **local** constraint — no 2PC | CockroachDB/Spanner global index (more ops, higher write latency) |
| Bloom filter on the read path | Absorbs the ~90% "available" checks in µs, in fixed memory | Cache every key (unbounded memory) |
| Redis `SET NX` reservation + DB `UNIQUE` | Fast rejection **and** an unconditional correctness backstop | Reservation only (loses correctness if Redis fails) |
| Single leader per shard + sync quorum + fencing | One serialization point per key; no acknowledged-write loss; no split-brain | Multi-leader (needs consensus on every write) |
| Cross-shard claim as a saga | Username/email live on different shards; avoids a distributed transaction | 2PC across shards (slower, more fragile) |
| CDC-fed Bloom (post-commit) | Filter is a rebuildable projection; never an authority | Update filter on write (can reflect aborted claims) |

## Repository contents

| Path | What it is |
|---|---|
| `README.md` | This overview. |
| `username-email-uniqueness-design.md` | The complete, finalized design document — requirements → final architecture. The source of truth. |
| `diagrams/architecture.md` | System architecture diagram (Mermaid) + explanation. |
| `diagrams/signup-flow.md` | Signup/claim sequence diagram (Mermaid) + explanation. |
| `ai-history/conversation.html` | Faithful transcript of the design conversation (prompts, responses, corrections, decisions) in original order. See the note inside that file about fidelity and the official export. |

## Reading order

1. This README for context.
2. `username-email-uniqueness-design.md` for the full design.
3. `diagrams/` for the visuals (render natively on GitHub).
4. `ai-history/conversation.html` for how the design was reached and reviewed.

> **Note on scope:** this service governs uniqueness at registration only. It is not an auth/login service or a general profile store.
