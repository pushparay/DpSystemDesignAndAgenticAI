---
title: The Scale Ladder — the same product from 1K users to 1B users and from 10 GB to 1 EB
slug: scale-ladder
track: system-design
order: 2
level: intermediate
minutes: 90
summary: The spine of the course. One product evolves rung by rung, with what breaks, what you add, what it costs and what you should NOT build yet.
prerequisites: [foundations]
visuals: [scale-morph, envelope-calc]
tags: [scaling, architecture, evolution, cost]
sources:
  - { title: "Scaling PostgreSQL to power 800 million ChatGPT users (OpenAI)", url: "https://openai.com/index/scaling-postgresql/", year: 2026 }
  - { title: "How Figma's databases team lived to tell the scale", url: "https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/", year: 2024 }
  - { title: "Running Trino at exabyte-scale data warehouse (Netflix, Trino Summit)", url: "https://trino.io/assets/blog/trino-summit-2024/trino-summit-2024-netflix.pdf", year: 2024 }
updated: 2026-12-11
---

## Learning goals

- For any rung, draw the architecture, name its bottleneck, and say what comes next.
- Understand that **users** and **data volume** are separate axes (an IoT/logging system can have 1K customers and 10 PB).
- Know the "don't build yet" list for each rung. Over-engineering early is as much a failure as under-engineering late.

## Intuition

Every rung has a **dominant constraint**:

| Rung | Dominant constraint |
|---|---|
| 1K–10K users | Product-market fit. Engineering time. |
| 100K | Availability of a single box; deploys without downtime |
| 1M | Database read load; p99 latency |
| 10M | Database write load and size; team coupling |
| 100M | Single-region blast radius; hottest table's write throughput; data pipeline volume |
| 1B | Speed of light, data residency, operating many regions; everything is a fleet |

The running example is **"Bazaar"**, a marketplace with users, listings, orders, payments, chat, search, notifications and analytics. It's generic enough to map onto Uber, Airbnb, Swiggy, Amazon or Etsy.

:::visual{id="scale-morph" caption="Drag the Scale Slider; the architecture morphs and each new component explains why it appeared."}
:::

## Mechanics — rung by rung

Assumptions for numbers: DAU = 30% of users, 30 requests/user/day, peak = 4× avg, writes = 10% of requests, average write payload 1 KB (plus indexes), replication ×3 for stored bytes.

---

### Rung 0 — 1K users (≈ 0.4 req/s avg)

```mermaid
flowchart LR
  U[Users] --> V["1 VM / PaaS: app + Postgres"]
  V --> B[(Daily backup to object storage)]
```

- **Build:** monolith (Rails/Django/Next.js/Go), one managed Postgres (smallest tier) or even SQLite+Litestream, object storage for uploads, a PaaS (Render, Fly, Railway, Vercel+Neon/Supabase).
- **Data:** < 10 GB.
- **Cost:** $20–100/mo.
- **Don't build:** microservices, Kubernetes, Kafka, a cache, sharding, multi-region. Each adds weeks and slows learning.
- **Do invest in:** migrations, backups + tested restore, structured logs, error tracking, a clean domain model (it's the expensive thing to change later).

### Rung 1 — 10K users (~3 req/s avg, ~12 peak)

Same as rung 0 + **managed Postgres with automated backups/PITR**, CDN for static assets, a background job runner (Sidekiq/Celery/BullMQ on Redis, or a Postgres-backed queue like pg-boss / Graphile Worker / River). Still a monolith.

### Rung 2 — 100K users (~35 req/s avg, ~140 peak)

```mermaid
flowchart LR
  U[Users] --> CDN --> LB[Load balancer]
  LB --> A1[App 1] & A2[App 2]
  A1 & A2 --> PG[(Postgres primary, Multi-AZ standby)]
  A1 & A2 --> Q[Job queue] --> W[Workers]
  A1 & A2 --> S3[(Object storage)]
```

- **Breaks:** single app box = single point of failure; deploys cause downtime.
- **Add:** stateless app tier behind a load balancer (≥ 2 instances across AZs), **Multi-AZ database** (synchronous standby, automatic failover ~30–120 s), sessions in signed cookies or Redis, blue/green or rolling deploys, uptime monitoring and alerting.
- **Data:** 10–100 GB.
- **Cost:** $300–2K/mo.

### Rung 3 — 500K–1M users (~350 req/s avg, ~1.4K peak; writes ~140/s)

- **Breaks:** DB CPU from reads; slow pages from N+1 queries; search via `LIKE '%x%'`; email/notification spikes block requests.
- **Add:**
  - **Query hygiene first:** indexes, `EXPLAIN ANALYZE`, kill N+1s, pagination by keyset (not OFFSET).
  - **Connection pooler** (PgBouncer / RDS Proxy) — Postgres processes are heavy; thousands of app connections kill it.
  - **Cache** (Redis/Valkey/Memcached): cache-aside for hot reads (listings, profiles), TTL + explicit invalidation on write.
  - **Read replicas** (1–3) for read-heavy endpoints that tolerate lag; route read-your-writes to the primary.
  - **Search index** (OpenSearch/Elasticsearch, Typesense, Meilisearch, or Postgres FTS + pg_trgm until it hurts).
  - **Async everything non-critical** via a queue (SQS / RabbitMQ / Redis streams).
  - **Analytics replica or a nightly ELT** into a warehouse (BigQuery/Snowflake/ClickHouse/Redshift). Never run heavy analytics on the OLTP primary.
- **Data:** 100 GB – 1 TB.
- **Cost:** $2K–15K/mo.

### Rung 4 — 10M users (~3.5K req/s avg, ~14K peak; ~1.4K writes/s)

```mermaid
flowchart LR
  U --> CDN --> GW[API gateway / LB]
  GW --> S1[Users svc] & S2[Listings svc] & S3[Orders svc] & S4[Chat svc]
  S1 --> DB1[(Users DB)]
  S2 --> DB2[(Listings DB)] --> ES[(Search)]
  S3 --> DB3[(Orders DB)]
  S4 --> KV[(Wide-column / KV for messages)]
  S1 & S2 & S3 & S4 --> R[(Redis cluster)]
  DB1 & DB2 & DB3 -->|CDC| K[[Kafka]] --> LH[(Lakehouse / Warehouse)]
  K --> N[Notification svc]
```

- **Breaks:**
  - One Postgres holds every domain; the largest tables reach hundreds of GB–few TB; vacuum, index builds and migrations become risky; the write primary is at 50–70% CPU at peak.
  - 30+ engineers in one codebase → deploy queue, coupling.
- **Add:**
  - **Functional partitioning (vertical sharding):** move domains (users, listings, orders, chat) to their own databases. This is the cheapest big win; Figma, Notion and many others did this first.
  - **Service boundaries along team boundaries** — a handful of well-defined services, not 200 nano-services.
  - **Purpose-fit stores:** chat/messages → Cassandra/ScyllaDB/DynamoDB (append-heavy, partition by conversation); counters → Redis; search → OpenSearch.
  - **Event backbone:** Kafka (or MSK/Confluent/Redpanda/Pub/Sub). Use **CDC (Debezium) + outbox** to publish domain events reliably.
  - **Lakehouse/warehouse** fed from Kafka; dbt for modelling.
  - **Autoscaling**, Kubernetes (or ECS/Cloud Run), IaC (Terraform/Pulumi), SLOs, on-call.
- **Data:** 1–20 TB OLTP; 10–200 TB analytics.
- **Cost:** $30K–300K/mo.
- **Don't build yet:** multi-region active-active; custom databases.

### Rung 5 — 100M users (~35K req/s avg, ~140K peak; ~14K writes/s; fan-out reads in the millions)

- **Breaks:**
  - The hottest entity table (orders, messages, events) exceeds what one primary can write or store (10s of TB).
  - A single region outage = total outage, which is now front-page news.
  - Batch pipelines can't finish in their window; small-file explosion in the lake.
  - Cache cluster becomes critical infrastructure; a cache flush = DB meltdown.
- **Add:**
  - **Horizontal sharding** of hot tables: by tenant/user/entity id, with a **routing layer** (Vitess for MySQL; Citus or a custom proxy for Postgres like Figma's DBProxy; or move that table to a natively distributed store such as DynamoDB, Cassandra, Spanner, CockroachDB, YugabyteDB, TiDB, Aurora DSQL).
  - **Global ids** (Snowflake-style 64-bit time-ordered ids or UUIDv7) — no auto-increment across shards.
  - **Cell-based architecture:** independent stacks each serving a slice of users; a router maps user → cell; limits blast radius of bad deploys.
  - **Second region**, usually **active-passive** first (async replication, RPO seconds, RTO minutes), then active-active for read paths.
  - **Stream processing** (Flink / Kafka Streams / Spark Structured Streaming) for real-time features (ETAs, fraud, feeds).
  - **Lakehouse with an open table format** (Iceberg/Delta/Hudi) on object storage, compaction services, a catalog, Trino/Spark/Snowflake/BigQuery.
  - **Platform teams:** data platform, storage, developer platform, SRE.
- **Data:** 50–500 TB OLTP across shards; 1–20 PB analytics.
- **Cost:** $0.5M–5M/mo.

### Rung 6 — 1B users (~350K req/s avg, ~1.4M peak; real systems often 10M+ QPS internally due to fan-out)

```mermaid
flowchart TB
  subgraph Global
    DNS[GeoDNS / Anycast edge] --> E1[Edge POPs + CDN + WAF]
  end
  subgraph R1[Region A]
    C1[Cell 1..n] --> D1[(Geo-partitioned OLTP)]
    C1 --> K1[[Kafka]]
  end
  subgraph R2[Region B]
    C2[Cell 1..n] --> D2[(Geo-partitioned OLTP)]
    C2 --> K2[[Kafka]]
  end
  E1 --> R1 & R2
  D1 <-->|replication / consensus| D2
  K1 <-->|MirrorMaker / cluster linking| K2
  K1 & K2 --> L[(Exabyte lakehouse on object storage)]
```

- **Breaks:** physics. A user in Mumbai can't wait 200 ms per write to Virginia; regulators require EU data in the EU; any global coordination path becomes the outage path.
- **Add:**
  - **Active-active multi-region** with a **home region per user/tenant** (geo-partitioning). Writes go to the home region; reads served locally where staleness is acceptable.
  - **Per-operation consistency:** globally-consistent store (Spanner, CockroachDB, Aurora DSQL, YugabyteDB) for the few invariants that need it (usernames, balances); eventually-consistent replication for everything else.
  - **Conflict handling:** idempotency keys, CRDTs for collaborative state, LWW only where loss is acceptable.
  - **Edge compute** for auth, personalization and rate limiting.
  - **Fleet-level automation:** automated failover drills, chaos engineering, progressive delivery per cell per region, capacity planning as a discipline.
  - **Tiered storage everywhere** (hot NVMe → warm SSD → object storage → archive).
- **Data:** PBs in OLTP-like stores; 100 PB – 1+ EB in analytics. (Netflix reported a 1+ EB warehouse, millions of Iceberg tables and 10+ PB ingested per day in 2024.)
- **Cost:** $10M+/mo; efficiency engineering pays for whole teams.

---

### The data axis (independent of users)

| Data size | Typical storage | Query approach | What breaks |
|---|---|---|---|
| < 100 GB | 1 Postgres | Anything works | — |
| 100 GB – 2 TB | Postgres + replicas; warehouse for analytics | Indexes, partial indexes, materialized views | Analytical queries on OLTP |
| 2 – 20 TB | Partitioned tables (by time), functional split | Partition pruning, summary tables | Vacuum, index rebuilds, backups/restore time |
| 20 – 500 TB | Sharded OLTP / distributed DB; lakehouse | Shard-local queries; columnar for analytics | Cross-shard joins, rebalancing, schema changes |
| 1 – 100 PB | Object storage + Iceberg/Delta; wide-column/KV for serving | Spark/Trino/Flink; pre-aggregation; Z-order/clustering | Small files, metadata scale, shuffle cost, egress $ |
| 100 PB – EB | Multiple lakes, tiered/erasure-coded storage, custom metadata services | Incremental processing, data contracts, aggressive TTL/deletion | Organizational: ownership, lineage, cost allocation |

At petabyte scale the slogan is **"move compute to data, never data to compute"**: query engines push predicates down to files, stream processors keep state local (RocksDB), and cross-region copies are budgeted like money.

## Scale ladder

:::scale-ladder
```yaml
- { rung: "1K", users: 1e3, arch: "Monolith + managed Postgres", bottleneck: "None", cost: "$20–100/mo" }
- { rung: "10K", users: 1e4, arch: "+ CDN, job queue, PITR", bottleneck: "None", cost: "$100–500/mo" }
- { rung: "100K", users: 1e5, arch: "LB + 2+ stateless apps, Multi-AZ DB", bottleneck: "SPOF, deploy downtime", cost: "$0.3–2K/mo" }
- { rung: "1M", users: 1e6, arch: "+ pooler, cache, replicas, search, queue, warehouse", bottleneck: "DB reads, p99", cost: "$2–15K/mo" }
- { rung: "10M", users: 1e7, arch: "Functional split, Kafka + CDC, purpose-fit stores, k8s", bottleneck: "DB writes/size, team coupling", cost: "$30–300K/mo" }
- { rung: "100M", users: 1e8, arch: "Horizontal sharding, cells, 2 regions, streaming, lakehouse", bottleneck: "Hot table, regional blast radius", cost: "$0.5–5M/mo" }
- { rung: "1B", users: 1e9, arch: "Active-active geo-partitioned, edge, EB lake", bottleneck: "Physics, residency, fleet ops", cost: "$10M+/mo" }
```
:::

## Trade-offs

:::tradeoffs
| Decision | Do it early when | Delay when |
|---|---|---|
| Microservices | Many teams (>5) need independent deploys | One team; domain still changing |
| Sharding | One table's growth curve crosses one-box limits within ~12 months | Read replicas + cache + functional split still have headroom (OpenAI ran ChatGPT on one Postgres primary with ~50 read replicas, 2026) |
| Multi-region | Regulatory residency; enterprise SLA ≥ 99.99%; global latency is a product feature | Single-market product; 99.9% acceptable |
| Kafka | Multiple consumers need the same events; replay needed | One producer → one consumer (use a queue) |
| Custom infra | Off-the-shelf demonstrably can't meet a need and you have a team to own it for years | Almost always |
:::

## Failure modes

- **Premature distribution:** 15 services, 3 engineers, every feature touches 5 repos.
- **Late sharding:** the migration starts when the primary is at 90% and every incident steals the team doing it. Start at ~50% headroom with a 12-month forecast.
- **Shared cache as a hidden database:** cache flush → thundering herd → outage.
- **Synchronous call chains** across 8 services: availability multiplies down, latency adds up.
- **Region "DR" never tested:** failover fails the day you need it.

## Interview angle

- **IC:** walk the ladder fast; spend most time on the rung the interviewer cares about.
- **EM:** "what we'd do this quarter vs next year", team topology per rung, migration plans with rollback.
- **Director:** cost curve per rung, build/buy, org design (platform teams appear at rung 4–5), risk register.
- **Architect:** the invariants that must hold at every rung (ids, idempotency, event contracts, tenancy model) so the system can grow without rewrites.

:::callout{type="interview"}
When asked "how would you scale this to 100×?", answer in three beats: **(1) what breaks first and the number that proves it, (2) the cheapest change that buys 10×, (3) the structural change that buys the next 10× and its migration plan.**
:::

## Check yourself

:::quiz
```yaml
- q: "At ~10M users, what is usually the cheapest big win for an overloaded single Postgres?"
  options: ["Horizontal sharding", "Functional (vertical) partitioning by domain", "Move to multi-region", "Switch to MongoDB"]
  answer: 1
  why: "Splitting domains onto separate databases is mostly application routing, no cross-shard logic, and often buys several × headroom."
- q: "A system has 2,000 enterprise customers and ingests 5 PB/year of telemetry. Which axis drives its architecture?"
  options: ["User axis", "Data axis", "Neither", "Both equally"]
  answer: 1
  why: "Low user count, huge data volume: design for ingestion, storage tiering and columnar analytics."
```
:::

## Sources

See frontmatter. Per-rung costs are order-of-magnitude estimates on public cloud list prices; validate for your workload.
