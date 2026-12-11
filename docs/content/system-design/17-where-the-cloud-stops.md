---
title: Where the cloud stops — what managed services really guarantee, and what is still yours
slug: where-the-cloud-stops
track: system-design
order: 17
level: principal
minutes: 80
summary: A precise map of what AWS/GCP/Azure do behind the scenes and what they don't. Real multi-region numbers (Aurora Global, DynamoDB MREC/MRSC, S3 RTC, Spanner, Cosmos DB), why cloud multi-region is hard, the October 2025 us-east-1 outage, and when to build your own at petabyte scale.
prerequisites: [multi-region, concepts/cells-static-stability, concepts/quorums-replication]
visuals: [responsibility-matrix, multi-region-topologies, outage-cascade, build-vs-buy-curve]
tags: [cloud, multi-region, managed-services, build-vs-buy, resilience, cost]
sources:
  - { title: "Aurora Global Database", url: "https://aws.amazon.com/rds/aurora/global-database/", year: 2026 }
  - { title: "Aurora Global Database switchover/failover docs", url: "https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html", year: 2026 }
  - { title: "DynamoDB global tables (MREC/MRSC)", url: "https://aws.amazon.com/dynamodb/global-tables", year: 2026 }
  - { title: "DynamoDB global tables MRSC GA", url: "https://aws.amazon.com/about-aws/whats-new/2025/06/amazon-dynamo-db-global-tables-multi-region-strong-consistency-generally-available", year: 2025 }
  - { title: "S3 Replication Time Control", url: "https://aws.amazon.com/s3/features/replication", year: 2026 }
  - { title: "Summary of the Amazon DynamoDB service disruption (us-east-1)", url: "https://aws.amazon.com/message/101925/", year: 2025 }
  - { title: "Aurora DSQL GA", url: "https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-aurora-dsql-generally-available", year: 2025 }
  - { title: "DataMesh: how Uber laid the foundations for the data lake cloud migration", url: "https://www.uber.com/blog/datamesh/", year: 2024 }
updated: 2026-12-11
---

## Learning goals

- Know, per building block, what the cloud does behind the scenes (🟢), what you configure (🟡), assemble (🟠) or build (🔴).
- Quote real cross-region guarantees: replication lag, RPO, RTO, conflict behaviour.
- Explain **why** multi-region is hard even on the best cloud: physics, async defaults, control planes, cross-service gaps, cost.
- Decide when building your own beats managed at PB–EB scale.

## Intuition

The cloud sells **per-service** guarantees. Your product needs **end-to-end** guarantees across 10–50 services, several regions and external APIs. Everything between those two, including consistency across services, failover orchestration, idempotency, tenancy, cost control and observability, is yours. The cloud is excellent at **durability and AZ-level availability inside one service and one region**. Above that, you're the architect.

## Mechanics

### 1. The responsibility matrix

:::visual{id="responsibility-matrix" caption="Rows: building blocks. Columns: single-AZ, multi-AZ, multi-region, multi-cloud. Cells: 🟢/🟡/🟠/🔴, with click-through to what happens behind the scenes."}
:::

| Building block | Multi-AZ (one region) | Multi-region | Notes |
|---|---|---|---|
| Object storage durability | 🟢 erasure-coded across AZs | 🟡 CRR you configure (async); RTC: 99.99% of objects within 15 min (SLA covers 99.9%) | Egress cost per GB replicated |
| Relational DB | 🟢 Multi-AZ sync standby / Aurora 6-way storage | 🟡 Aurora Global: async storage replication, typically <1 s, promote <1 min, **RPO = lag (seconds)** | Single writer region; write forwarding optional |
| Distributed SQL | 🟢 | 🟢/🟡 Spanner multi-region configs, Aurora DSQL (active-active strong, 2 regions + witness), Cosmos DB strong | Write latency ≥ inter-region RTT |
| KV | 🟢 DynamoDB 3-AZ Paxos | 🟡 Global tables **MREC** (multi-active, ~1–2 s, LWW) or **MRSC** (strong, zero RPO, limited region sets, feature limits, higher write latency) | Mode can't be changed after creation |
| Cache | 🟢/🟡 | 🟠 Global Datastore (Redis) async; app-level invalidation across regions | Cold caches after failover |
| Queues/streams | 🟢 | 🟠 MSK Replicator / MirrorMaker / Pub/Sub cross-region topics; offset translation | Ordering & dedup across failover are yours |
| Compute | 🟢 ASGs across AZs | 🟠 Pre-provisioned capacity in other region (static stability) | Launching during a regional event may fail |
| DNS / global routing | 🟢 | 🟡 Route 53 / Cloud DNS policies, global LBs | TTLs, health-check design |
| Identity / IAM / secrets | 🟢 | 🟡 replicate secrets/keys; some control-plane ops are global | Know which depend on one home region |
| Cross-service transactions | 🔴 | 🔴 | Sagas/outbox/idempotency (Concepts 05, 11) |
| Failover orchestration | 🟡 | 🟠/🔴 runbooks, ARC, automation, game days | The **decision** to fail over is yours |
| Tenancy, cells, quotas | 🔴 | 🔴 | Concepts 16 |
| Cost governance | 🟡 | 🟠 | Cross-AZ and cross-region transfer dominates at PB |

### 2. Why cloud multi-region is hard (even when every service is excellent)

1. **Physics.** Synchronous cross-region writes cost ≥ 1 RTT (60–200 ms). That's why the defaults are **async**, and async means **RPO > 0** and possibly stale reads.
2. **Conflict semantics.** Multi-active defaults are **last-writer-wins** (DynamoDB MREC; Cosmos DB default). Concurrent writes silently lose data unless you design homes, CRDTs or strong mode.
3. **Per-service islands.** Aurora fails over on its schedule, DynamoDB replicates on its own, S3 replicates within 15 minutes, and Kafka replicates separately. After a failover, **your services' data is at different points in time** (a DB row exists but the S3 object it references hasn't arrived; the order exists but its Kafka event replayed twice).
4. **Control-plane dependency.** Failover = promote, re-point DNS, scale up, which are all control-plane operations. During the 19–20 Oct 2025 us-east-1 event, a race condition in DynamoDB's DNS automation emptied the regional endpoint record. That cascaded to services depending on DynamoDB, including EC2 instance launches and network load balancer health checks, for roughly 15 hours. Global tables replicas in other regions stayed reachable, but replication to and from us-east-1 lagged.
5. **Hidden global dependencies.** Some global features and many customers' tooling (CI/CD, IdP, monitoring SaaS) live in one region. Multi-region apps still went down through these.
6. **Quotas & capacity.** The failover region needs reserved capacity, raised quotas, warm caches and connection pools. Otherwise it collapses under the shifted load.
7. **Cost.** Two full regions ≈ 2× infra; cross-region replication of PBs costs transfer fees on every byte, every time.
8. **Testing.** Most teams never fail over in production, so the first real failover is also the first test.

:::visual{id="outage-cascade" caption="Replay: DNS empty record → DynamoDB unreachable → dependent control-plane ops fail → health checks misfire → retry storms. Toggle static stability and see survivors."}
:::

### 3. Who does what in the multi-region profile service (SD 14 #42) on each cloud

| Need | AWS | GCP | Azure | You still own |
|---|---|---|---|---|
| Strong global uniqueness (usernames) | DynamoDB MRSC or Aurora DSQL | Spanner multi-region | Cosmos DB strong (single write region) or SQL Hyperscale + app | Key design, latency budget |
| Home-region user data | Aurora per region + Global DB for DR | Spanner regional + read replicas / AlloyDB cross-region | Azure SQL geo-replication / Cosmos DB | Routing, residency, migration of users |
| Global read model | DynamoDB MREC | Bigtable replication / Spanner read replicas | Cosmos DB multi-region reads | CDC pipeline, staleness contract |
| Object storage | S3 CRR + RTC | Dual/multi-region buckets (turbo replication: RPO 15 min) | GRS/GZRS | What to replicate, cost |
| Failover | ARC routing controls, Global DB switchover | Global LB + Spanner (automatic) | Front Door + failover groups | Decision, drills, data reconciliation |

### 4. When does building your own win?

:::visual{id="build-vs-buy-curve" caption="Monthly cost vs scale for managed vs self-run vs custom; includes team cost and risk. Drag scale from 10 TB to 10 EB."}
:::

Build (🔴) is justified when **at least two** hold:
- **Scale economics:** managed price × volume ≫ cost of a dedicated team (typically PB–EB storage, millions of QPS, GPU fleets).
- **Semantics gap:** you need behaviour no service offers (tenant-aware placement, custom consistency, cross-store transactions, special conflict resolution).
- **Independence:** regulatory or business need to survive a provider control-plane outage or to run multi-cloud/on-prem.
- **Performance:** tail latency or hardware-specific needs (NVMe, RDMA, GPUs) that managed layers can't meet.
- **Organizational capacity:** a team that can own it for 5+ years.

Real examples:
- **Build**: Meta (Tectonic, TAO), Google (Colossus, Spanner), LinkedIn (Northguard replacing Kafka at 32T records/day), Uber (Docstore on MySQL; LedgerStore), Figma (DBProxy on RDS), Netflix (Data Gateway abstractions over Cassandra/EVCache).
- **Buy/migrate to cloud**: Uber moved its ~1.5 EB HDFS batch lake (500K Presto queries and 370K Spark apps daily) to GCS. Cloud quotas and IAM limits forced a new ownership/bucket model (DataMesh), so even "buy" needed significant 🟠 engineering.
- **Middle path (most companies):** managed primitives + your own **abstraction layer** (Netflix KV DAL pattern) so you can swap backends later.

### 5. The PB-scale reality check

At 10 PB+:
- **Storage cost** matters less than **request, transfer and compute cost** (LIST/GET counts, cross-AZ shuffles, re-reads).
- Every "copy" (another region, another engine's format, another team's extract) multiplies cost. Design one copy + open table formats + multi-engine access.
- **Quotas and metadata limits** become architecture constraints (buckets per project, partitions per table, topics per cluster).
- Managed services still win for **undifferentiated** layers (object storage durability, KMS, IAM). Teams mostly build **control planes, abstractions and data layout**, not disks.

## Scale ladder

:::scale-ladder
```yaml
- { rung: "≤1M users / ≤10 TB", stance: "Buy everything; single region multi-AZ; cross-region backups" }
- { rung: "10M / 100 TB", stance: "Buy; warm standby region; assemble CDC, idempotency, failover runbooks" }
- { rung: "100M / 1–10 PB", stance: "Buy primitives, build abstractions (data gateway, cell router, metadata catalog); active-active reads" }
- { rung: "1B / 100 PB–EB", stance: "Selective build where economics/semantics demand (storage tiers, logs, serving stores); multi-region by design; provider-independence plan" }
```
:::

## Trade-offs

:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Managed multi-region (Global DB, global tables) | RPO of seconds OK, one service | Need cross-service point-in-time consistency |
| Strong multi-region (Spanner/DSQL/MRSC) | Invariants global, zero RPO | Latency-critical writes, unsupported regions/features |
| Own abstraction layer over managed stores | Many teams, future migrations likely | Small org |
| Full custom storage | EB scale + team + semantics gap | Anything less |
:::

## Failure modes

Believing "multi-AZ = HA" for region events; assuming RPO 0 from async replication; failover that depends on launching capacity; mismatched recovery points across services; hidden single-region SaaS dependencies; cross-region bills that exceed compute bills.

## Interview angle

- **IC:** "What exactly does Aurora Global Database guarantee?" (async, <1 s typical, promote <1 min, RPO seconds).
- **Architect:** composite RPO across services; reconciliation after failover; abstraction layer.
- **Director:** build vs buy with TCO and risk; concentration risk on a single provider region; how you'd use the 2025 us-east-1 incident in a resilience review.

## Check yourself

:::quiz
```yaml
- q: "DynamoDB global tables in multi-Region eventual consistency mode resolve concurrent writes by…"
  options: ["Paxos across regions", "Last-writer-wins", "CRDT merge", "Rejecting both"]
  answer: 1
  why: "MREC replicates asynchronously and reconciles with LWW; MRSC avoids conflicts via strong consistency."
- q: "Your DB fails over with 3 s RPO and S3 replication is 99.99% within 15 min. Main risk?"
  options: ["None", "DB rows referencing objects not yet replicated (inconsistent recovery points)", "Higher latency", "DNS TTL"]
  answer: 1
  why: "Different services recover to different points in time; you need reconciliation."
```
:::

## Sources

See frontmatter.
