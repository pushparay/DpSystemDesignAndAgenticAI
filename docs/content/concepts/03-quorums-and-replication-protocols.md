---
title: Quorums & replication protocols — primary-backup, chain, quorum, storage-level
slug: quorums-replication
track: concepts
order: 3
level: advanced
minutes: 55
summary: The menu of ways to keep copies in sync, what each guarantees, how Aurora, DynamoDB, S3, Cassandra and Kafka actually replicate under the hood, and which knobs you own.
visuals: [quorum-sim, chain-replication, aurora-quorum]
tags: [replication, quorum, chain-replication, isr, aurora]
sources:
  - { title: "Amazon Aurora: Design Considerations (SIGMOD)", url: "https://www.amazon.science/publications/amazon-aurora-design-considerations-for-high-throughput-cloud-native-relational-databases", year: 2017 }
  - { title: "Chain Replication for Supporting High Throughput and Availability (OSDI)", url: "https://www.cs.cornell.edu/home/rvr/papers/OSDI04.pdf", year: 2004 }
  - { title: "Aurora Global Database documentation", url: "https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html", year: 2026 }
  - { title: "Apache Kafka replication design", url: "https://kafka.apache.org/documentation/#replication", year: 2026 }
updated: 2026-12-11
---

## Why you're reading this

"We have 3 replicas" says nothing about safety. The real questions are: how many must acknowledge before the client hears "OK"? Which copy does a read go to? What happens to the copies that missed a write? The answers decide whether you lose data in a failover and whether users see stale reads.

## Where it shows up

Every replicated store: RDS/Aurora, DynamoDB, S3, Kafka/MSK, Cassandra, Redis replicas, Elasticsearch shards, vector databases, and your own caches and logs. It decides RPO in every disaster-recovery plan and whether a user sees their own write.

## Who does it for you, and which knobs you own

| Service | Behind the scenes | Your knobs (🟡) |
|---|---|---|
| **RDS Multi-AZ** | Synchronous block/instance-level replication to a standby (or 2 readable standbys in Multi-AZ cluster) | Instance class, failover testing, connection retry logic |
| **Aurora (in-region)** | Compute ships **redo log records** to a distributed storage layer: 6 copies across 3 AZs, write quorum 4/6, read quorum 3/6; storage repairs itself | Replicas count, failover priority tiers |
| **Aurora Global Database** | Storage-level **asynchronous** replication to up to 10 secondary regions; typically < 1 s lag; promotion < 1 min; RPO = lag at failure (seconds) | `rds.global_db_rpo` (PG) to cap RPO (can stall writes), which region to promote, app-level failover |
| **DynamoDB** | 3 replicas/partition across AZs (Paxos); writes ack after 2 of 3 durable | `ConsistentRead=true` for strong reads (leader); global tables mode (MREC/MRSC) |
| **DynamoDB global tables MREC** | Replicates via streams to other regions, usually within 1–2 s; **last-writer-wins** on conflict | Route writes per item to one region if LWW loss is unacceptable |
| **S3** | Erasure-coded across ≥3 AZs before PUT returns (Standard); strong read-after-write consistency since 2020 | Cross-region replication (async), Replication Time Control (99.99% within 15 min) |
| **Kafka / MSK** | Leader + followers, ISR | `acks=all`, `min.insync.replicas=2`, `unclean.leader.election=false`, rack awareness |
| **Cassandra / Keyspaces** | Leaderless quorums per DC | Consistency levels (LOCAL_QUORUM, EACH_QUORUM), RF per DC |

:::visual{id="aurora-quorum" caption="Aurora: 6 segments in 3 AZs; lose an AZ and writes continue at 4/6; lose AZ+1 and reads still work."}
:::

## How it works — the menu of protocols

| Protocol | Write ack after | Read from | Guarantees | Examples |
|---|---|---|---|---|
| **Async primary-backup** | primary only | primary (strong) / replicas (stale) | RPO > 0 on failover | Postgres/MySQL async replicas, Aurora Global Database cross-region |
| **Semi-sync** | primary + ≥1 replica | primary | RPO ≈ 0 for single failure | MySQL semi-sync, Postgres `synchronous_standby_names` |
| **Synchronous standby** | primary + standby | primary | RPO 0; latency + availability coupling | RDS Multi-AZ (classic), Cloud SQL HA |
| **Quorum (W of N)** | W replicas | R replicas; R+W>N for overlap | Tunable; needs read repair | Cassandra, DynamoDB-style |
| **Storage quorum** | 4 of 6 storage segments | any, via log apply | Survives AZ+1 failure for writes | Aurora storage |
| **Chain replication** | tail (after flowing head→tail) | tail | Strong, high throughput | CRAQ, Azure Storage-like stream designs, some object stores |
| **ISR (in-sync replicas)** | leader + all ISR (acks=all) with min.insync.replicas | leader (or follower fetch) | No loss if ≥ min ISR survive | Kafka |
| **Consensus log** | majority | leader / lease reads | Linearizable | Spanner, CockroachDB, etcd (see 02) |

:::visual{id="quorum-sim" caption="Tune N, R, W; fail nodes; watch read repair."}
:::

:::visual{id="chain-replication" caption="Writes flow head → middle → tail; reads at tail are always committed."}
:::

## When you must build it yourself (or tune it)

- **Cross-service replication** (DB → search → cache → lake) is never covered by one service's replication. You assemble it with CDC (🟠).
- **Application-defined RPO across regions**: the cloud gives async with "typically < 1 s". If the business needs a *guaranteed* bound, you must add commit-time checks (Aurora PG `global_db_rpo`, or app-level quorum across regions), and accept the latency.
- **PB-scale object replication**: S3 CRR replicates objects, but you still design *what* to replicate (only gold tables? only metadata?) because cross-region egress at PB scale is a top-3 cost line.
- **Custom stores** (log systems, vector stores, feature stores) where you choose chain vs quorum vs consensus.

## Where the cloud falls short

- "Multi-region" in most managed databases means **async replication + manual or semi-managed failover**. RPO is "seconds", not zero, and depends on lag at the moment of failure.
- **Conflicts are your problem** in multi-writer modes: LWW silently drops one write.
- Replication **between different services** has no transactional guarantee.
- Replicas lag under write bursts exactly when you most need them (launches, incidents).

## How the giants did it

- **Aurora**: "the log is the database". Shipping only redo records over the network cut I/O massively vs mirrored MySQL.
- **Azure Storage**: stream layer with chain-like replication of extents inside a stamp, plus async geo-replication between stamps.
- **Kafka at LinkedIn**: ISR + rack awareness; at 32T records/day the partition/metadata scale of this model pushed them to Northguard (log striping + sharded metadata).
- **Meta Tectonic**: per-tenant choice of replication vs Reed-Solomon encoding per file type (blob vs warehouse).

## AI & agentic angle

- **Checkpoints**: training checkpoints (TB-scale) are written in parallel to object storage. Teams choose "fast local replicas first, async durable copy later" (two-tier) so GPUs don't idle waiting for slow quorum writes.
- **Vector indexes**: replicas for QPS; most vector DBs replicate asynchronously, so a just-upserted chunk may be missing from some replicas. Decide whether RAG reads need read-your-writes (e.g. a user uploads a doc and asks about it immediately: route to the primary or wait on an index version).
- **Agent memory**: writes from an agent step must be durable before the next step reads them. Use a strongly consistent store (or read-your-writes tokens) for working memory, and eventual for long-term semantic memory.

## Failure modes

`acks=1` with unclean leader election → silent loss; async replica promoted with seconds of missing orders; R+W≤N "for speed" → stale reads presented as fresh; replica lag alarms that nobody owns.

## Interview angle

- Explain exactly what "3 replicas" means in your design: ack rule, read rule, failover rule, RPO number.
- Know Aurora's 4/6 and Kafka's `acks=all` + `min.insync.replicas` cold.

## Check yourself

:::quiz
```yaml
- q: "Aurora Global Database's cross-region RPO is…"
  options: ["Always zero", "Equal to replication lag at failure, typically seconds", "15 minutes", "Undefined"]
  answer: 1
  why: "Cross-region replication is asynchronous; data at risk equals the lag."
- q: "Kafka settings that prevent losing acknowledged writes when one broker dies:"
  options: ["acks=1", "acks=all with min.insync.replicas=2 and unclean election off", "linger.ms=0", "compression=none"]
  answer: 1
  why: "Ack only after ISR has it, require ≥2 in ISR, never elect an out-of-sync leader."
```
:::

## Connections

Prerequisites: SD 01, Concepts 02. Used in: SD 06, SD 08, SD 10, Concepts 09, 14; SD 17.

## Sources

See frontmatter.
