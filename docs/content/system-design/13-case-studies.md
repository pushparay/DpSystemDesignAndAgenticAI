---
title: Case studies — how the giants actually scaled
slug: case-studies
track: system-design
order: 13
level: principal
minutes: 120
summary: Structured teardowns of OpenAI, Figma, Notion, Discord, Uber, Netflix, Meta, Amazon, Google, LinkedIn, Shopify, Stripe and Slack. Each covers the problem, the numbers, the design, the trade-offs, and what to steal.
tags: [case-studies]
sources:
  - { title: "Scaling PostgreSQL to power 800 million ChatGPT users", url: "https://openai.com/index/scaling-postgresql/", year: 2026 }
  - { title: "How Figma's databases team lived to tell the scale", url: "https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/", year: 2024 }
  - { title: "Herding elephants: sharding Postgres at Notion", url: "https://www.notion.com/blog/sharding-postgres-at-notion", year: 2021 }
  - { title: "How Discord stores trillions of messages", url: "https://discord.com/blog/how-discord-stores-trillions-of-messages", year: 2023 }
  - { title: "Uber: Docstore integrated cache (CacheFront)", url: "https://www.uber.com/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache/", year: 2024 }
  - { title: "Uber: How LedgerStore supports trillions of indexes", url: "https://www.uber.com/blog/how-ledgerstore-supports-trillions-of-indexes/", year: 2024 }
  - { title: "Netflix: Running Trino at exabyte scale", url: "https://trino.io/assets/blog/trino-summit-2024/trino-summit-2024-netflix.pdf", year: 2024 }
  - { title: "TAO: Facebook's Distributed Data Store for the Social Graph", url: "https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf", year: 2013 }
  - { title: "Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service (USENIX ATC)", url: "https://www.usenix.org/conference/atc22/presentation/elhemali", year: 2022 }
  - { title: "Spanner (OSDI)", url: "https://research.google/pubs/spanner-googles-globally-distributed-database-2/", year: 2012 }
updated: 2026-12-11
---

Format per case: **Context → Numbers → Architecture → Key decisions → Trade-offs → Steal this**. Each case gets a `scale-morph`-style diagram during build. Re-verify numbers with `/review-lesson` before publishing.

---

## 1. OpenAI — one Postgres primary for ~800M ChatGPT users (2026)
- **Context:** ChatGPT and API metadata on PostgreSQL; read-heavy.
- **Numbers:** one Azure Database for PostgreSQL flexible server primary; ~50 geo-distributed read replicas; millions of QPS; ~10× DB load growth in a year.
- **Architecture:** primary handles writes → cascading WAL replication to regional replicas; PgBouncer pods on Kubernetes; caching; workload isolation tiers.
- **Key decisions:** scale up + scale out reads instead of sharding; move shardable write-heavy workloads to other stores (e.g. Cosmos DB); forbid new tables on the main cluster; rate-limit and lazy writes; guard against retry amplification. Microsoft worked on replica-lag fixes and write scale-out features.
- **Trade-offs:** single-writer ceiling remains; strict discipline required.
- **Steal this:** *sharding is not the first answer for read-heavy systems*; protect the primary like a scarce resource.

## 2. Figma — horizontally sharding RDS Postgres (2020–2024)
- **Numbers:** ~100× DB growth since 2020; tables with billions of rows and several TB.
- **Path:** largest RDS instance → read replicas + PgBouncer → vertical partitioning (high-traffic tables into own DBs) → horizontal sharding (~9-month project, 2024).
- **Architecture:** *colos* of tables sharing a shard key (UserID/FileID/OrgID); **logical sharding** (views + per-shard poolers on one DB) before **physical sharding** via logical replication; **DBProxy** in Go parses SQL to AST, routes to shards, does load-shedding/hedging; later **PGKeeper** (own pooler) and FigCache (Redis layer).
- **Trade-off:** chose build-on-RDS over adopting a NewSQL DB because of team expertise and incremental risk; supports a restricted SQL subset.
- **Steal this:** separate *logical* from *physical* sharding so you can roll back.

## 3. Notion — 480 logical shards (2021, resharded 2023)
- **Design:** shard key = workspace id; 480 logical shards (Postgres schemas) across 32 physical databases initially; chosen because 480 has many divisors (easy to rebalance onto 40, 48, 60, 80, 96… machines).
- **Migration:** double-write, backfill, verification, cutover; later expanded to more machines using logical replication.
- **Steal this:** many logical shards with friendly divisors; tenant-scoped key keeps nearly all queries single-shard.

## 4. Discord — trillions of messages (MongoDB → Cassandra → ScyllaDB)
- **Numbers:** early 2022: 177 Cassandra nodes, trillions of messages; after migration 72 ScyllaDB nodes; p99 historical reads ~15 ms (from 40–125 ms).
- **Design:** partition key `(channel_id, bucket)` with time buckets to bound partition size; Rust **data services** between API and DB do **request coalescing** (many readers of the same hot message → one DB query) and consistent-hash routing by channel.
- **Migration:** custom Rust migrator (~3.2M rows/s), done in ~9 days vs months estimated.
- **Steal this:** coalesce hot reads close to the DB; bound partitions by time.

## 5. Uber — Docstore, CacheFront, LedgerStore, Schemaless lineage
- **Docstore:** in-house distributed DB on MySQL; tens of PBs; tens of millions req/s; layers: stateless query engine, stateful storage engine (Raft-replicated MySQL partitions), control plane.
- **CacheFront:** integrated Redis cache in the query layer with CDC-based invalidation; 40M+ reads/s; removed per-team cache logic.
- **LedgerStore:** immutable ledger store; trillions of indexes, PB-scale index storage; strongly consistent indexes via intent + commit only where needed, eventually consistent indexes built async elsewhere.
- **Steal this:** standardize hard problems (caching, indexing) in the platform; per-index consistency choice.

## 6. Netflix — exabyte lakehouse & Iceberg
- **Numbers (2024):** 1+ EB warehouse; 3M+ Iceberg tables; largest ~36 PB; 10+ PB ingested and 9+ PB deleted per day.
- **Design:** S3 + Iceberg + Trino/Spark/Flink; Metacat metadata; Maestro workflows; incremental processing.
- **Origin:** Iceberg built at Netflix (2017) because Hive tables couldn't give atomicity/perf at PB scale.
- **Steal this:** retention/deletion is as important as ingestion; open table formats decouple engines.

## 7. Meta — TAO and memcache
- **TAO:** graph-aware cache + MySQL for the social graph (objects + associations); read-optimized, leader/follower cache tiers per region, async cross-region; billions of reads/s.
- **Memcache at Facebook:** leases to prevent stale sets/stampedes, regional pools, mcrouter.
- **Steal this:** model data as objects + typed edges; cache tiers with leases.

## 8. Amazon — DynamoDB
- **Design:** partitions with Multi-Paxos replication groups across AZs; request routers; adaptive capacity and auto-split for hot partitions; global admission control; predictable single-digit-ms latency as the product promise; global tables for multi-region.
- **Steal this:** design for **predictability** (p99) over peak throughput; isolate tenants.

## 9. Google — Spanner (and Bigtable)
- **Spanner:** Paxos groups per split; TrueTime (GPS + atomic clocks) bounds clock uncertainty → commit-wait gives external consistency; globally distributed SQL.
- **Bigtable:** sorted wide-column on GFS/Colossus, tablets auto-split.
- **Steal this:** if you can bound clock error, you can order global transactions; otherwise use HLC + uncertainty intervals (CockroachDB).

## 10. LinkedIn — Kafka, Pinot, Espresso
- Kafka built here for activity streams; trillions of messages/day across clusters. Pinot for real-time user-facing analytics ("Who viewed my profile"). Espresso document store on MySQL.
- **Steal this:** the log as the integration backbone; separate serving analytics (Pinot) from warehouse.

## 11. Shopify — pods & flash sales
- Multi-tenant MySQL sharded into **pods** (cells): each pod = isolated set of datastores for a subset of shops; shop moves between pods online; heavy load-testing for Black Friday; Vitess adoption for some workloads.
- **Steal this:** cells for blast radius + tenant mobility.

## 12. Stripe — idempotency and DocDB
- Idempotency keys on every mutating API; online data migrations framework; DocDB (built on MongoDB) with a data-movement platform for zero-downtime shard splits; very high availability targets.
- **Steal this:** idempotency as an API contract; invest early in data-movement tooling.

## 13. Slack — Vitess
- Moved from per-workspace MySQL shards to Vitess to escape hot-workspace limits and enable flexible sharding (by channel for messages).
- **Steal this:** the original shard key (workspace) stopped fitting once very large customers appeared. Choose keys knowing your largest tenant will keep growing.

---

### Cross-case patterns (memorize)
1. Most of these companies stayed on a relational database much longer than people expect: **pool, cache, replicate, split by domain, then shard**.
2. **Logical before physical** sharding, with many logical shards.
3. **Request coalescing** and cache leases appear wherever there are hot keys.
4. **CDC** keeps caches, search and lakes in sync.
5. **Per-operation consistency**, never one model for the whole system.
6. **Cells/pods** to cap blast radius.
7. At PB–EB scale, **deletion, compaction and metadata** become the hard problems.
