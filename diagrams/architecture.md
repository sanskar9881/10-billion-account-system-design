# Architecture Diagram

High-level system architecture for the username/email uniqueness service. This is the finalized view from [`../username-email-uniqueness-design.md`](../username-email-uniqueness-design.md) §6; see that document for the reasoning, capacity math, and trade-offs.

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

## How to read it

- **Edge** is stateless and replicated across regions. The **router** normalizes the key, computes `hash(norm_value)`, and maps it to exactly one shard — and thus to that shard's Bloom partition, Redis slot, and DB leader.
- **Fast path** holds only fixed-size structures: the Bloom/cuckoo filter partitions (~36 GB total for 2×10¹⁰ keys at 0.1% FPR) and a hot Redis cache plus the reservation keyspace. Nothing here grows with query volume.
- **Authoritative store** is per-shard PostgreSQL. A given username and the same account's email usually live on **different shards** (A and B); the **account coordinator** — distributed by `idempotency_key` so retries dedupe on one shard — ties the two writes together via a saga (see [`signup-flow.md`](signup-flow.md)).
- **Bloom updates flow post-commit** from each shard's CDC / logical-decoding stream, so the filter is a deterministic projection of committed rows and can only ever shortcut work — correctness lives in the DB `UNIQUE` constraint.

## Layering rule

Only the database `UNIQUE` constraint is authoritative. Everything above it (Bloom filter, Redis cache, Redis reservation) is an optimization and may be stale or unavailable without ever producing a duplicate.
