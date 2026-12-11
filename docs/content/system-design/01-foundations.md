---
title: Foundations — numbers, estimation, and the laws you can't break
slug: foundations
track: system-design
order: 1
level: foundation
minutes: 45
summary: Latency numbers, back-of-envelope estimation, CAP and PACELC, consistency models, and the vocabulary every later lesson builds on.
visuals: [latency-ladder, envelope-calc, cap-pacelc-explorer]
tags: [estimation, latency, cap, pacelc, consistency]
sources:
  - { title: "Designing Data-Intensive Applications (Kleppmann)", url: "https://dataintensive.net/", year: 2017 }
  - { title: "Consistency Tradeoffs in Modern Distributed Database System Design (Abadi, PACELC)", url: "https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf", year: 2012 }
  - { title: "Jepsen consistency models map", url: "https://jepsen.io/consistency", year: 2024 }
updated: 2026-12-11
---

## Learning goals

- Estimate peak QPS, bandwidth, storage and node count for any product in under 3 minutes.
- Explain why the physical latency hierarchy decides most architecture choices.
- State CAP precisely, explain why PACELC is more useful day to day, and place real databases on it.
- Distinguish linearizability, serializability, snapshot isolation, causal and eventual consistency.

## Intuition

Distributed systems are shaped by two facts: **light is slow** (≈ 1 ms per 100 km of fibre one way, more with routing) and **machines fail all the time** (at 10,000 disks, several die every day). Every technique in this course is a way to hide latency or survive failure while keeping data correct enough for the business.

## Mechanics

### 1. Latency numbers (order of magnitude, 2020s hardware)

| Operation | ~Time | Humanized (1 ns = 1 s) |
|---|---|---|
| L1 cache reference | 1 ns | 1 s |
| Branch mispredict | 3 ns | 3 s |
| L2 cache | 4 ns | 4 s |
| Mutex lock/unlock | 17 ns | 17 s |
| Main memory reference | 100 ns | ~2 min |
| Compress 1 KB (fast codec) | 2 µs | ~33 min |
| Read 1 MB sequentially from RAM | 3 µs | ~1 h |
| NVMe SSD random 4K read | 15–100 µs | 4–28 h |
| Round trip within same AZ | 100–500 µs | 1–6 days |
| Read 1 MB sequentially from NVMe | ~50 µs | ~14 h |
| Round trip across AZs (same region) | 0.5–2 ms | 6–23 days |
| HDD seek | 5–10 ms | 2–4 months |
| Round trip US-East ↔ US-West | ~60–70 ms | ~2 years |
| Round trip Mumbai ↔ Virginia | ~180–220 ms | ~6 years |

:::visual{id="latency-ladder" caption="Toggle 'humanized' to feel the gaps."}
:::

Consequences you'll reuse constantly:
- A **synchronous cross-region write** costs at least one inter-region RTT (60–200 ms). That's why globally-consistent databases are slower on writes, and why most global systems keep a "home region" per user.
- A **cache hit in memory** (~0.1–1 ms over the network) vs an **SSD-backed DB read** (~1–5 ms incl. query) vs a **cross-region read** (~100 ms) — a 10–100× ladder.
- **Sequential beats random** by 10–1000×. LSM trees, Kafka logs and columnar files all exist to turn random I/O into sequential I/O.

### 2. Back-of-the-envelope estimation

The formula chain (memorize this):

```
DAU            = MAU × dau_ratio                (typical 0.2–0.6)
avg QPS        = DAU × actions_per_user_per_day / 86,400
peak QPS       = avg QPS × peak_factor          (2–10×; 3–5× is a safe default)
write QPS      = peak QPS × write_fraction
storage/day    = writes/day × bytes_per_record
storage/year   = storage/day × 365 × replication_factor × (1 + index_overhead)
bandwidth      = QPS × avg_response_bytes
nodes          = peak QPS / per_node_capacity × headroom(1.5–2)
```

Handy constants: 1 day ≈ 10^5 s (86,400). 1M requests/day ≈ 12 QPS avg. 1B/day ≈ 12K QPS avg. 1 trillion/day ≈ 12M QPS avg.

Worked example — **chat app, 100M MAU**:
- DAU 50M; each sends 40 messages/day → 2B messages/day → ~23K writes/s avg, ~100K/s peak.
- Reads (opening chats) 10× writes → ~1M reads/s peak (mostly cache/fan-out).
- 2B × 200 B = 400 GB/day raw → ~146 TB/year → ×3 replication ≈ 440 TB/year. In 5 years you're past 2 PB. **This is a petabyte system even though it's "only" 100M users.**

:::visual{id="envelope-calc" caption="Change inputs; watch every derived number update with the formula shown."}
:::

### Per-node rules of thumb (2025-era hardware, highly workload-dependent)

| Component | Ballpark per node |
|---|---|
| Stateless API (Go/Java/Rust) | 5K–50K simple req/s |
| Postgres/MySQL on big NVMe box | 10K–100K simple point queries/s; writes 5K–50K/s; comfortably up to a few TB, painful past ~10–30 TB per instance |
| Redis (single shard) | 100K–1M ops/s |
| Kafka broker | 100s of MB/s in; cluster of tens of brokers → GB/s |
| Cassandra/ScyllaDB node | 10K–100K+ writes/s; 1–10 TB per node typical |
| Object storage (S3/GCS) | effectively unlimited aggregate; per-prefix request limits apply (thousands of req/s, auto-scales) |

### 3. CAP and PACELC

- **CAP:** when a network **partition** happens, a replicated system must choose between **Consistency** (linearizable: every read sees the latest write, or errors) and **Availability** (every request to a non-failed node gets a non-error response). You cannot opt out of P in a distributed system.
- **PACELC:** *if Partition → A or C; Else → Latency or Consistency.* Partitions are rare; the **E** branch — paying latency for synchronous coordination on every request — is what you feel daily.

| System | P: A or C | E: L or C |
|---|---|---|
| DynamoDB (default), Cassandra, ScyllaDB, Riak | PA | EL (tunable) |
| Spanner, CockroachDB, Aurora DSQL, YugabyteDB, FoundationDB | PC | EC |
| MongoDB (majority writes/reads) | PC | EC (tunable to EL) |
| Single-primary Postgres + async replicas | PC on primary; replicas serve stale | EL on replicas |
| Cosmos DB | tunable: strong / bounded staleness / session / consistent prefix / eventual | |

:::visual{id="cap-pacelc-explorer" caption="Cut the link between regions; pick CP or AP and watch what clients see."}
:::

### 4. Consistency models (strongest → weakest, simplified)

- ***Strict serializability*** = serializable transactions + real-time order. (Spanner, FoundationDB, CockroachDB ≈ close.)
- ***Linearizability*** — single-object: once a write completes, all later reads see it.
- ***Serializability*** — transactions appear in *some* serial order (not necessarily real-time).
- ***Snapshot isolation*** — each txn reads a consistent snapshot; prevents most anomalies but allows write skew. (Postgres "Repeatable Read", Oracle "Serializable".)
- ***Causal consistency*** — if A causes B, everyone sees A before B. Achievable while staying available.
- ***Read-your-writes / monotonic reads*** — session guarantees; cheap and often enough for UX.
- ***Eventual consistency*** — replicas converge if writes stop. Says nothing about *when*.

Rule: **pick the weakest model the business can tolerate per operation, not per system.** A payment ledger needs serializable; a like counter needs eventual; a profile edit needs read-your-writes.

### 5. Availability math

- Availability of components in **series** multiplies: three 99.9% dependencies → 99.7%.
- In **parallel** (redundant): 1 − (1 − a)^n. Two independent 99% replicas → 99.99%.
- "Nines" budget per year: 99.9% = 8.8 h, 99.99% = 53 min, 99.999% = 5.3 min.
- **RPO** = how much data you can lose; **RTO** = how long you can be down. Async replication ⇒ RPO > 0.

## Scale ladder

:::scale-ladder
```yaml
- rung: "10K users"
  bottleneck: "None. Estimation matters only to avoid over-building."
  arch: "One box"
- rung: "1M users"
  bottleneck: "DB reads; p99 latency from N+1 queries"
  arch: "Cache + replicas"
- rung: "100M users"
  bottleneck: "Single-writer DB, cross-AZ latency, blast radius"
  arch: "Partitioning, async pipelines, cells"
- rung: "1B users"
  bottleneck: "Speed of light between regions, regulatory data residency"
  arch: "Multi-region, geo-partitioned data, per-operation consistency"
```
:::

## Trade-offs

:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Strong consistency everywhere | Money, inventory, uniqueness constraints | Global low-latency writes, high-volume telemetry |
| Eventual consistency | Feeds, counters, analytics, caches | Anything where a stale read causes a wrong irreversible action |
| Session guarantees (RYW) | User-facing edits | Cross-user invariants |
:::

## Failure modes

- Estimating avg QPS and sizing for it → falls over at daily peak or on launch day.
- Ignoring replication factor and index overhead → storage off by 3–5×.
- Assuming the network is reliable → retries without idempotency create duplicates.
- Treating "eventual" as "within a second" → users see their own post disappear.

## Interview angle

- **IC:** do the estimation out loud, state assumptions, round aggressively.
- **EM:** connect numbers to cost and team size ("100K writes/s means sharding, which is a 2-quarter project for a team of 4").
- **Director:** tie consistency choices to business risk and SLAs.
- **Architect:** pick consistency per operation; explain PACELC placement of every datastore in your design.

## Check yourself

:::quiz
```yaml
- q: "1 billion requests per day is roughly how many requests per second on average?"
  options: ["1,200", "12,000", "120,000", "1.2 million"]
  answer: 1
  why: "1e9 / 86,400 ≈ 11,574."
- q: "Which PACELC class pays latency on every write even without partitions?"
  options: ["PA/EL", "PC/EC", "PA/EC only during partitions", "None"]
  answer: 1
  why: "EC means it chooses consistency over latency in normal operation — synchronous coordination."
- q: "Snapshot isolation allows which anomaly that serializable prevents?"
  options: ["Dirty read", "Lost update on the same row", "Write skew", "Non-repeatable read"]
  answer: 2
  why: "Two txns read overlapping data and write disjoint rows, jointly violating an invariant."
```
:::

## Sources

See frontmatter.
