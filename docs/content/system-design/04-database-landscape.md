---
title: The database landscape — 60+ databases compared, and how to choose
slug: database-landscape
track: system-design
order: 4
level: advanced
minutes: 90
summary: Every major database family, the products in it (GA, preview and emerging), what data and workload each fits, its scale ceiling, consistency, and when to pick or avoid it. Seeds data/databases.yaml for the Database Atlas.
prerequisites: [db-internals]
visuals: [db-atlas]
tags: [databases, comparison, oltp, olap, nosql, newsql, vector, time-series, graph]
sources:
  - { title: "Amazon Aurora DSQL GA announcement", url: "https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-aurora-dsql-generally-available", year: 2025 }
  - { title: "Amazon S3 Vectors GA", url: "https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available", year: 2025 }
  - { title: "Databricks agrees to acquire Neon", url: "https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems", year: 2025 }
  - { title: "How Discord stores trillions of messages", url: "https://discord.com/blog/how-discord-stores-trillions-of-messages", year: 2023 }
  - { title: "Uber Docstore integrated cache (CacheFront)", url: "https://www.uber.com/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache/", year: 2024 }
  - { title: "DB-Engines ranking", url: "https://db-engines.com/en/ranking", year: 2026 }
updated: 2026-12-11
---

## Learning goals

- Map any workload to 2–3 candidate database families within a minute.
- Know the flagship products in each family, their consistency model, scale ceiling and operational cost.
- Defend a choice by **access pattern, consistency need, scale curve, team skill and cost**, not popularity.

## Intuition

Start from **access patterns**, not data shape:
1. How do I **write** it? (rate, size, append vs update, burstiness)
2. How do I **read** it? (by key, by range, ad-hoc filters, aggregations, full-text, similarity, graph traversal)
3. What **consistency** does each operation need?
4. How big will it get, and how fast?
5. Who will run it at 3 a.m.?

:::callout{type="insight"}
The default answer at most companies is still **Postgres (or MySQL) + Redis + object storage + a warehouse/lakehouse**. Every additional database must earn its place by an access pattern the default can't serve at your scale.
:::

## Mechanics — the families

Legend: **Consistency** S = strong/linearizable or serializable, T = tunable, E = eventual. **Ceiling** = practical single-cluster scale before heroic effort. **Ops** = operational burden self-hosted (L/M/H); managed reduces it.

### 1. Relational OLTP (single-primary)

| DB | Notes | Consistency | Ceiling | Managed |
|---|---|---|---|---|
| **PostgreSQL** | Extensions (PostGIS, pgvector, TimescaleDB, Citus), JSONB, rich SQL. Default choice. | S on primary | ~10–30 TB / tens of K writes/s per primary; reads scale with replicas | RDS, Aurora PG, Cloud SQL, AlloyDB, Azure Flexible Server, Neon/Lakebase, Supabase, Crunchy, PlanetScale Postgres |
| **MySQL / MariaDB** | InnoDB; mature replication; Vitess ecosystem for sharding | S on primary | similar to PG; Vitess removes ceiling | RDS, Aurora MySQL, Cloud SQL, PlanetScale |
| **SQL Server / Oracle** | Enterprise features, licences | S | very large vertical scale; Oracle RAC shared-disk | Azure SQL, OCI |
| **SQLite / libSQL (Turso), DuckDB (OLAP)** | Embedded; edge replicas | S local | single node | Turso, Cloudflare D1 |

*Pick:* almost every new product. *Avoid as the only store when:* one table needs sustained >50K writes/s, or multi-region writes with low latency.

### 2. Distributed SQL / NewSQL (horizontal, strongly consistent)

| DB | Notes | Consistency | Ceiling | Managed |
|---|---|---|---|---|
| **Google Spanner** | TrueTime, external consistency, global; PostgreSQL interface available | S (strict) | effectively unlimited; powers Google-scale workloads | GCP |
| **CockroachDB** | PG-wire compatible, Raft ranges, geo-partitioning (REGIONAL BY ROW) | S (serializable) | hundreds of nodes, PBs | Cockroach Cloud; licence changed to enterprise-only free tier for small cos (2024) |
| **YugabyteDB** | PG-compatible query layer on DocDB (Raft) | S | hundreds of nodes | Yugabyte Aeon |
| **TiDB** | MySQL-compatible; TiKV (Raft) + TiFlash columnar (HTAP) | S (SI) | PB-scale reported | TiDB Cloud |
| **Amazon Aurora DSQL** | Serverless, PG-compatible, active-active multi-region with strong consistency; GA May 2025; coordinates across regions only at commit | S | "virtually unlimited" per AWS; PG feature subset | AWS |
| **Azure Cosmos DB for PostgreSQL (Citus)** | Distributed Postgres via sharding extension | S per shard; distributed txns | 100s of TB | Azure; Citus OSS |
| **SingleStore** | Distributed row+column, HTAP | S | large | SingleStore Helios |
| **FoundationDB** | Ordered KV with strict serializable txns; layer architecture (Apple, Snowflake metadata) | S | very large | self-host |

*Pick:* you need SQL + transactions + horizontal write scale or multi-region writes. *Avoid:* latency-critical single-region apps that fit on one Postgres (commit latency and cost are higher); heavy use of PG extensions not supported.

### 3. Key-value & wide-column (partitioned, high throughput)

| DB | Notes | Consistency | Ceiling | Managed |
|---|---|---|---|---|
| **Amazon DynamoDB** | Serverless; partition key + sort key; global tables: MREC (multi-active, async ~1–2 s, last-writer-wins) or MRSC (multi-region strong consistency, zero RPO, GA June 2025, limited region sets, mode fixed at creation) | T (eventual / strong per read) | effectively unlimited; Amazon retail-scale | AWS |
| **Apache Cassandra** | Leaderless, tunable quorum, LSM, multi-DC native | T | 1000+ nodes, PBs | DataStax Astra, Keyspaces, Instaclustr |
| **ScyllaDB** | C++ Cassandra/DynamoDB-compatible; shard-per-core | T | Discord moved trillions of messages from 177 Cassandra nodes to 72 ScyllaDB nodes (2023) | Scylla Cloud |
| **Google Bigtable / HBase** | Sorted wide-column; range scans; Bigtable powers Google services | S per row | PBs | GCP; HBase self/EMR |
| **Redis / Valkey / Dragonfly / KeyDB** | In-memory data structures; Valkey is the Linux Foundation fork after Redis's 2024 licence change (Redis 8 later added AGPL option) | S single shard / E replicas | TB-range RAM clusters | ElastiCache/MemoryDB, Memorystore, Azure Cache, Redis Cloud, Upstash |
| **Aerospike** | Hybrid memory (index in RAM, data on SSD), ad-tech favourite | T/S | very high TPS | Aerospike Cloud |
| **etcd / ZooKeeper / Consul** | Small, strongly consistent config/coordination | S (Raft/ZAB) | GBs; not for data | managed in k8s |
| **Uber Docstore (in-house)** | Built on MySQL; tens of PBs, tens of millions req/s (2024) | S per partition | — | internal |

*Pick:* access by known key(s) at huge throughput; time-ordered per-entity data (messages, events, sessions, carts). *Avoid:* ad-hoc querying, multi-entity transactions, unknown future query patterns.

### 4. Document

| DB | Notes | Consistency | Ceiling | Managed |
|---|---|---|---|---|
| **MongoDB** | Flexible docs, sharding, multi-doc txns, Atlas Search/Vector | T (majority = S) | large sharded clusters, PBs | Atlas |
| **Azure Cosmos DB (NoSQL API)** | Multi-model, global distribution, 5 consistency levels, SLAs | T | global | Azure |
| **Couchbase** | KV + docs + SQL++; mobile sync | T | large | Capella |
| **Firestore / Firebase** | Realtime sync for apps | S (Firestore) | large, with per-doc write limits | GCP |
| **Amazon DocumentDB** | MongoDB-API on Aurora-like storage | S | large | AWS |
| **Postgres JSONB** | Often enough | S | PG ceiling | — |

### 5. Analytical (OLAP) & real-time analytics

| DB | Notes | Best for |
|---|---|---|
| **Snowflake** | Separated storage/compute, Iceberg tables, data sharing | Enterprise warehouse |
| **BigQuery** | Serverless, Dremel, BigLake/Iceberg | Ad-hoc PB scans, GCP shops |
| **Databricks SQL** | Lakehouse on Delta/Iceberg, Photon | Spark-centric orgs, ML |
| **Amazon Redshift** | MPP, RA3 managed storage, serverless | AWS warehouse |
| **ClickHouse** | Columnar, MergeTree, extremely fast aggregations; ClickHouse Cloud | Logs, product analytics, observability |
| **Apache Druid / Apache Pinot** | Real-time ingestion from Kafka, sub-second slice-and-dice at high concurrency (Pinot at LinkedIn/Uber) | User-facing analytics |
| **StarRocks / Apache Doris** | MPP, real-time, lakehouse queries | Fast BI on lake |
| **DuckDB / MotherDuck** | In-process OLAP | Local/small-medium analytics, embedded |
| **Trino / Presto / Starburst, Spark SQL, Dremio** | Query engines (not storage) over lakehouse | Federated + lake queries |

### 6. Time-series

TimescaleDB (Postgres extension; hypertables, compression), InfluxDB 3 (Arrow/Parquet-based), QuestDB, Prometheus + Thanos/Cortex/Mimir (metrics), VictoriaMetrics, Amazon Timestream (incl. for InfluxDB), ClickHouse (often used as TSDB). *Pick by:* ingest rate, cardinality (unique series count is the real limit), retention + downsampling.

### 7. Search

Elasticsearch, OpenSearch, Apache Solr, Vespa (search + ranking + vectors at Yahoo/Spotify scale), Typesense, Meilisearch, Algolia (SaaS), Postgres FTS/ParadeDB (BM25 in Postgres). Search indexes are **derived data** — feed them via CDC, never write them as the source of truth.

### 8. Vector (see AI track for depth)

| Option | Type | Notes |
|---|---|---|
| **pgvector / pgvectorscale** | PG extension | HNSW/IVFFlat/DiskANN-style; great up to tens of millions of vectors per node with filters + transactions |
| **Pinecone** | SaaS, serverless | Separated storage/compute; namespaces for multi-tenancy |
| **Milvus / Zilliz** | OSS/managed | Billions of vectors; GPU indexes |
| **Weaviate, Qdrant, Chroma, LanceDB** | OSS/managed | Hybrid search, filtering, embedded options (LanceDB on object storage) |
| **Vespa** | OSS/managed | Large-scale hybrid ranking |
| **Amazon S3 Vectors** | Object storage with native vector query; GA Dec 2025; up to 2B vectors/index, ~100 ms warm queries, positioned as up to 90% cheaper | Cold/warm large corpora; pair with OpenSearch for hot |
| **OpenSearch / Elasticsearch kNN, MongoDB Atlas Vector, Redis vector, Cosmos DB vector, AlloyDB ScaNN, Oracle 23ai, BigQuery vector search** | built-in | Avoid a new system if your primary DB already does it well enough |

### 9. Graph

Neo4j, Amazon Neptune, TigerGraph, JanusGraph, Memgraph, Dgraph, Kùzu (embedded), Spanner Graph, Meta TAO (in-house social graph over MySQL + cache). *Pick:* multi-hop traversals (fraud rings, knowledge graphs, recommendations). *Avoid:* when 1–2 hop queries can be done with joins/adjacency lists.

### 10. Streams-as-storage & object storage

- **Kafka** (with tiered storage), Redpanda, WarpStream/Confluent Freight (Kafka API on object storage), Apache Pulsar (BookKeeper), Kinesis, Pub/Sub, Event Hubs. A log *is* a database for event-sourced systems.
- **Object storage** (S3, GCS, Azure Blob, R2, MinIO): the bottom layer of every PB system. S3 Express One Zone for low-latency; S3 Tables (managed Iceberg).
- **Open table formats:** Apache Iceberg, Delta Lake, Apache Hudi, Apache Paimon (streaming lakehouse). Iceberg came out of Netflix's Hive problems and is now supported by every major vendor.

### 11. Emerging / watch list (verify status before use)

- **Serverless Postgres convergence:** Neon (acquired by Databricks for ~$1B in 2025; now Lakebase), Supabase, PlanetScale Postgres, Aurora Serverless v2/DSQL, Azure HorizonDB (announced 2025).
- **Postgres sharding projects:** Citus, PgDog, Multigres (Vitess-for-Postgres effort), pgEdge (multi-master).
- **Object-storage-native systems:** WarpStream, Turbopuffer (vector/FTS on S3), SlateDB (LSM on object storage), Neon-style page servers.
- **Embedded analytics:** DuckDB everywhere, chDB, Apache DataFusion-based engines.
- **AI-native data:** LanceDB/Lance format, vector-in-everything, agent memory stores.

## Decision guide

```mermaid
flowchart TD
  A[New data domain] --> B{Need multi-row transactions / constraints?}
  B -- yes --> C{Fits one primary for 2+ years?}
  C -- yes --> PG[Postgres / MySQL + replicas]
  C -- no --> D{Multi-region writes or SQL required?}
  D -- yes --> DS[Distributed SQL: Spanner / CockroachDB / Yugabyte / TiDB / DSQL]
  D -- no --> SH[Sharded MySQL (Vitess) or Postgres (Citus/proxy)]
  B -- no --> E{Access by key at very high rate?}
  E -- yes --> KV[DynamoDB / Cassandra / ScyllaDB / Bigtable]
  E -- no --> F{Aggregations over huge history?}
  F -- yes --> OL[Warehouse / Lakehouse / ClickHouse / Pinot]
  F -- no --> G{Text relevance / similarity / graph hops?}
  G -- text --> SE[OpenSearch / Elastic / Vespa]
  G -- similarity --> VE[pgvector → dedicated vector DB / S3 Vectors]
  G -- graph --> GR[Neo4j / Neptune / adjacency in KV]
```

:::visual{id="db-atlas" caption="Filter by workload and scale; compare up to four databases on a radar chart."}
:::

## Scale ladder

:::scale-ladder
```yaml
- { rung: "≤1M users", pick: "Postgres + Redis + S3 + managed warehouse" }
- { rung: "10M", pick: "+ OpenSearch, + Kafka, + wide-column/KV for one append-heavy domain" }
- { rung: "100M", pick: "Sharded RDBMS or distributed SQL for core entities; KV for high-QPS; lakehouse (Iceberg) for analytics; Pinot/ClickHouse for real-time" }
- { rung: "1B", pick: "Geo-partitioned distributed SQL for invariants; multi-region KV; tiered EB lake; in-house layers over commodity engines (Docstore, TAO, LedgerStore)" }
```
:::

## Trade-offs

:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Postgres everywhere | Small team, evolving schema, < 10 TB hot | Firehose writes, global writes |
| DynamoDB | Known key-based access, spiky traffic, AWS-native, no ops | Ad-hoc queries, complex txns, cost at sustained very high throughput vs provisioned self-managed |
| Cassandra/Scylla | Multi-DC write-heavy, time-ordered | Small team without ops depth; secondary-index-heavy reads |
| Spanner/Cockroach/DSQL | Global invariants, SQL, scale | Ultra-low single-region latency; cost-sensitive small apps |
| MongoDB | Document-shaped aggregates, flexible schema, fast iteration | Heavy relational joins/invariants |
| ClickHouse/Pinot | Sub-second analytics on events | OLTP |
:::

## Failure modes

- **Polyglot sprawl:** 9 databases, 9 on-call skill sets, no one expert in any.
- **Wrong partition key** in DynamoDB/Cassandra → hot partitions; fix requires full data migration.
- **Search as source of truth** → data loss on reindex.
- **Licence surprise** (Redis, Elastic, Cockroach, MongoDB SSPL changes) → plan exit options.

## Interview angle

- **IC:** justify DB per access pattern; name partition and sort keys.
- **EM:** team skills, managed vs self-hosted, migration risk.
- **Director:** vendor lock-in, licence risk, cost at 10× and 100×, consolidation strategy.
- **Architect:** consistency per operation, CDC between stores, source-of-truth vs derived stores.

## Check yourself

:::quiz
```yaml
- q: "Messages per channel, read latest-first, trillions total, write-heavy. Best family?"
  options: ["Single Postgres", "Wide-column/KV partitioned by (channel, time bucket)", "Graph DB", "Columnar warehouse"]
  answer: 1
  why: "Known access path, append-heavy, partition by channel+bucket to bound partition size — Discord's design."
- q: "Which is derived data and should be rebuilt from a source of truth?"
  options: ["Ledger table", "Search index", "User table", "Kafka topic used for event sourcing"]
  answer: 1
  why: "Search indexes are projections fed by CDC."
```
:::

## Sources

See frontmatter. Product capabilities change quickly; `data/databases.yaml` must carry `verified: YYYY-MM` per entry.
