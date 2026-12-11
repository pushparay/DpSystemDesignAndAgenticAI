---
title: Replication, consensus, consistency & multi-region design
slug: multi-region
track: system-design
order: 6
level: principal
minutes: 100
summary: Leader/follower, multi-leader and leaderless replication; Raft and quorums; replication lag; four multi-region topologies with real RPO/RTO/latency numbers; conflict resolution with LWW, CRDTs and home regions.
prerequisites: [foundations, sharding]
visuals: [replication-lag, quorum-sim, raft-election, multi-region-topologies]
tags: [replication, raft, paxos, quorum, multi-region, crdt, rpo, rto, geo-partitioning]
sources:
  - { title: "Spanner: Google's Globally-Distributed Database", url: "https://research.google/pubs/spanner-googles-globally-distributed-database-2/", year: 2012 }
  - { title: "In Search of an Understandable Consensus Algorithm (Raft)", url: "https://raft.github.io/raft.pdf", year: 2014 }
  - { title: "Amazon Aurora DSQL is now generally available", url: "https://aws.amazon.com/blogs/aws/amazon-aurora-dsql-is-now-generally-available/", year: 2025 }
  - { title: "Supporting ChatGPT on PostgreSQL in Azure (Microsoft)", url: "https://techcommunity.microsoft.com/blog/adforpostgresql/supporting-chatgpt-on-postgresql-in-azure/4490247", year: 2026 }
  - { title: "CRDTs: Conflict-free Replicated Data Types (Shapiro et al.)", url: "https://hal.inria.fr/inria-00609399/document", year: 2011 }
updated: 2026-12-11
---

## Learning goals

- Explain the three replication styles and their failure behaviour.
- Reason with quorums (R + W > N) and Raft (majority commit, leader election).
- Fix replication-lag anomalies (read-your-writes, monotonic reads).
- Design for two+ regions, choosing among four topologies with explicit **write latency, RPO, RTO, consistency, cost**.
- Resolve conflicts properly: avoid them (home region), detect (version vectors), merge (CRDT), or accept loss (LWW).

## Intuition

Replication buys **availability, durability, read scale and locality**. The bill is **lag or latency**. Sync replication makes you wait for the slowest acknowledged replica. Async replication means a replica can be behind, and a failover can lose the tail of writes. Multi-region turns that wait from 1 ms into 60–200 ms, and that cost is what shapes global architecture.

## Mechanics

### 1. Replication styles
| Style | Write path | Failover | Examples |
|---|---|---|---|
| **Single-leader** | Leader writes, streams log to followers (sync / semi-sync / async) | Promote follower (data loss = unreplicated tail if async) | Postgres, MySQL, MongoDB replica sets, Kafka partitions |
| **Multi-leader** | Several leaders accept writes, replicate to each other async | Any leader continues | MySQL group repl. (multi-primary), BDR/pgEdge, CouchDB, DynamoDB global tables, Cosmos DB multi-region writes |
| **Leaderless** | Client/coordinator writes to N replicas, waits for W | None needed | Dynamo, Cassandra, ScyllaDB, Riak |
| **Consensus groups** (Raft/Paxos per shard/range) | Leader proposes, majority acks before commit | Automatic, no committed-data loss | Spanner, CockroachDB, TiKV, YugabyteDB, etcd, Kafka KRaft metadata |

### 2. Quorums

:::visual{id="quorum-sim" caption="Set N, R, W; fail nodes; watch read-repair reconcile versions."}
:::

- R + W > N ⇒ read and write sets overlap ⇒ reads see the latest acknowledged write (absent sloppy quorums and clock-based conflict issues).
- Common: N=3, W=2, R=2 (balanced); W=1, R=3 (fast writes); W=3, R=1 (fast reads).
- **Sloppy quorum + hinted handoff** improve availability but break the overlap guarantee.
- Anti-entropy: **read repair**, **Merkle-tree** repair between replicas.

### 3. Raft in one paragraph

:::visual{id="raft-election" caption="Kill the leader; watch timeouts, a new term, votes, and log catch-up. Partition the minority: it can't commit."}
:::

One leader per **term**. Followers that miss heartbeats become candidates and request votes; majority wins. The leader appends entries, replicates, and **commits once a majority has persisted them**. A 5-node group tolerates 2 failures. A minority partition cannot commit, which is exactly why consensus is CP. Cost: every write waits for the majority round trip. Across 3 regions, that RTT to the nearest majority is your commit latency floor.

### 4. Replication lag & session guarantees

:::visual{id="replication-lag" caption="Write then read from a lagging replica; enable fixes one by one."}
:::

- **Read-your-writes:** route the user's reads to the primary for N seconds after a write, or carry the write's LSN/GTID and have the replica wait until it has applied it (`pg_last_wal_replay_lsn`, MySQL `WAIT_FOR_EXECUTED_GTID_SET`).
- **Monotonic reads:** pin a session to one replica.
- **Consistent prefix:** keep causally related writes in the same partition.
- At scale, lag is a cascade risk: OpenAI's single-primary Postgres serves about 50 geo-distributed read replicas. Before a launch, Microsoft found several of those replicas lagging and worked on the fix. Replica lag gets watched like an SLO.

### 5. The four multi-region topologies

:::visual{id="multi-region-topologies" caption="Switch topology; send writes; fail a region; read off latency, RPO, RTO."}
:::

| Topology | Writes | Write latency | RPO on region loss | RTO | Consistency | Complexity |
|---|---|---|---|---|---|---|
| **A. Active-passive (warm standby)** | One region | local (few ms) | seconds (async lag) | minutes (promote + DNS) | strong in primary | Low |
| **B. Active-active, read-local / write-home** | Each user/tenant has a home region; writes routed there | local for local users; +RTT for travellers | seconds for that region's data (async to others) or 0 with sync standby in-region | minutes per region | strong per home; stale elsewhere | Medium |
| **C. Active-active multi-writer (async)** | Any region | local | ~0 for availability; conflicts possible | ~0 | eventual; needs conflict resolution | High (correctness) |
| **D. Consensus across regions** (Spanner, CockroachDB, YugabyteDB, Aurora DSQL) | Any region | ≥ RTT to quorum (tens–100+ ms); DSQL coordinates only at commit | 0 | ~0 (automatic) | strong / serializable | Medium (vendor does it) — highest $ |

How to choose:
- **Most companies:** A for the database + stateless compute in both regions; then B as you grow.
- **Global consumer apps (1B users):** B as default + D for the small set of global invariants + C (with CRDT/LWW) for low-value, high-volume data (presence, likes, view counts).
- **Fintech / ledgers:** B or D; never C for balances.

### 6. Placement patterns for global data
- **Geo-partitioning:** row's home region column (CockroachDB `REGIONAL BY ROW`, Spanner placements, Yugabyte tablespaces) ⇒ local latency + residency compliance.
- **Global tables:** read-mostly data replicated everywhere with fast local reads and slow writes (CockroachDB `GLOBAL` tables).
- **Follower reads / bounded staleness:** read slightly old data locally without leader round trip.
- **Witness regions:** a third region that only votes (Aurora DSQL uses a log-only witness), cheaper than full replicas.

### 7. Conflict resolution
1. **Avoid:** single home per entity (topology B). This is the best option.
2. **Last-writer-wins (LWW):** simple, loses data, needs good clocks (hybrid logical clocks). OK for idempotent overwrites (profile picture).
3. **Version vectors + app merge:** detect concurrent writes, keep siblings, merge in app (Dynamo shopping cart).
4. **CRDTs:** data types that merge deterministically: G-counter/PN-counter, OR-set, LWW-register, RGA/sequence for text (Figma-like collaborative editing, Automerge, Yjs).
5. **Escrow / reservations:** split a global limit (inventory 1,000) into per-region allotments; rebalance periodically.

### 8. Failover engineering
- Health signals must be **independent of the failing region**.
- Avoid split brain: fencing tokens, leases, consensus-based leader election.
- **Static stability:** the surviving region should not need to *do* anything (scale up, change config) to survive. Pre-provision.
- DNS TTLs, client retries with jitter, idempotency keys so replayed requests don't double-charge.
- **Game days:** fail a region quarterly.

## Scale ladder

:::scale-ladder
```yaml
- { rung: "≤1M", topology: "Single region, Multi-AZ sync standby, cross-region backups (RPO hours)" }
- { rung: "10M", topology: "Active-passive warm standby region; async DB replication; infra as code" }
- { rung: "100M", topology: "Active-active stateless; write-home per user; Kafka replicated; quarterly failover drills" }
- { rung: "1B", topology: "Many regions; geo-partitioned data; consensus stores for invariants; CRDTs for collaborative state; cells per region" }
```
:::

## Trade-offs

:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Async replication | Latency matters more than last seconds of data | Ledger/balances without other safeguards |
| Sync in-region + async cross-region | Default for serious systems | — |
| Cross-region consensus | Global invariants, zero RPO mandated | Chatty write paths; cost-sensitive |
| Multi-writer + CRDT | Collaborative / commutative data | Non-commutative invariants (balances, unique names) |
:::

## Failure modes

- Async failover loses the last N seconds of orders; then the old primary comes back and **both** accept writes (split brain).
- LWW with skewed clocks silently drops newer writes.
- "Active-active" that shares one global DB primary: two regions of compute, one point of failure.
- Retry storms after regional failover overwhelm the survivor (OpenAI described retries amplifying load into a vicious cycle).

## Interview angle

- **IC:** explain R/W quorums and read-your-writes fixes.
- **EM:** failover runbook, drills, on-call ownership across regions.
- **Director:** RPO/RTO as business decisions with cost per nine; compliance (GDPR, India DPDP Act data localisation rules).
- **Architect:** per-entity topology (B for user data, D for usernames/ledger, C for counters), clocks, conflict model.

:::callout{type="interview"}
Script for "replicate across two regions": *"First I classify data by consistency need. User-owned data gets a home region with sync standby in-AZ and async to the other region: RPO seconds, RTO minutes, and writes stay local. Global invariants go to a consensus store, where I pay one RTT per write. Commutative high-volume data replicates multi-writer as CRDTs. Then I make failover statically stable and drill it."*
:::

## Check yourself

:::quiz
```yaml
- q: "N=5, W=3. What minimum R guarantees overlap?"
  options: ["1", "2", "3", "5"]
  answer: 2
  why: "R + W > N → R > 2 → R = 3."
- q: "Why is 'home region per user' usually preferred over multi-writer?"
  options: ["Cheaper storage", "It avoids write conflicts while keeping local latency for most users", "It needs no replication", "It gives zero RPO"]
  answer: 1
  why: "Single writer per entity eliminates conflicts; most users act from their home region."
```
:::

## Sources

See frontmatter.
