---
title: Hyperscaler internals — how Google, Meta, Microsoft, Amazon, Netflix, LinkedIn and Uber handle exabytes
slug: hyperscaler-internals
track: system-design
order: 18
level: principal
minutes: 100
summary: Layer-by-layer teardown of the internal stacks that run at exabyte scale (storage, metadata, databases, logs, compute, analytics), the numbers each company has published, and the common design patterns you can reuse.
prerequisites: [concepts/metadata-at-scale, concepts/erasure-coding, lakehouse]
visuals: [hyperscaler-stack-compare]
tags: [google, meta, microsoft, amazon, netflix, linkedin, uber, exabyte]
sources:
  - { title: "A peek behind Colossus, Google's file system", url: "https://cloud.google.com/blog/products/storage-data-transfer/a-peek-behind-colossus-googles-file-system", year: 2021 }
  - { title: "How Colossus optimizes data placement for performance", url: "https://cloud.google.com/blog/products/storage-data-transfer/how-colossus-optimizes-data-placement-for-performance", year: 2025 }
  - { title: "Spanner's modern columnar storage engine", url: "https://cloud.google.com/blog/products/databases/spanner-modern-columnar-storage-engine", year: 2025 }
  - { title: "Facebook's Tectonic Filesystem (FAST)", url: "https://www.usenix.org/conference/fast21/presentation/pan", year: 2021 }
  - { title: "Meta's AI storage blueprint at scale", url: "https://engineering.fb.com/2026/07/01/data-infrastructure/metas-ai-storage-blueprint-at-scale/", year: 2026 }
  - { title: "Big Data Processing at Microsoft: Hyper Scale (Cosmos/SCOPE)", url: "https://www.microsoft.com/en-us/research/publication/big-data-processing-at-microsoft-hyper-scale-massive-complexity-and-minimal-cost/", year: 2021 }
  - { title: "The Cosmos big data platform at Microsoft (@Scale talk)", url: "https://atscaleconference.com/videos/the-cosmos-big-data-platform-at-microsoft-over-a-decade-of-progress-and-a-decade-to-look-forward-ivan-santa-maria-filho/", year: 2022 }
  - { title: "After 20 years, simplicity remains the most important aspect of S3 (ITPro)", url: "https://www.itpro.com/cloud/cloud-storage/after-20-years-simplicity-remains-the-singular-most-important-aspect-of-amazon-s3", year: 2026 }
  - { title: "Introducing Netflix's Key-Value Data Abstraction Layer", url: "https://netflixtechblog.com/introducing-netflixs-key-value-data-abstraction-layer-1ea8a0a11b30", year: 2024 }
  - { title: "Netflix: Running Trino at exabyte scale", url: "https://trino.io/assets/blog/trino-summit-2024/trino-summit-2024-netflix.pdf", year: 2024 }
  - { title: "LinkedIn introduces Northguard (BigDATAwire)", url: "https://www.bigdatawire.com/2025/06/25/linkedin-introduces-northguard-its-replacement-for-kafka", year: 2025 }
  - { title: "Uber DataMesh / GCP migration", url: "https://www.uber.com/blog/datamesh/", year: 2024 }
updated: 2026-12-11
---

## Learning goals

- Describe each hyperscaler's stack layer by layer.
- Quote published numbers with year and source.
- Extract the recurring patterns and apply them at your scale.

:::visual{id="hyperscaler-stack-compare" caption="Pick a layer (storage, metadata, DB, log, compute, analytics); compare Google, Meta, Microsoft, Amazon, Netflix, LinkedIn, Uber side by side."}
:::

## Google

| Layer | System | Key facts |
|---|---|---|
| Cluster storage | **Colossus** (successor to GFS) | Metadata stored in **Bigtable** via scalable "curators"; "custodians" handle durability/rebalancing; client does encoding (Reed-Solomon); one cluster scales to exabytes and tens of thousands of machines; multiple filesystems exceed 10 EB each (2025) |
| Placement | Colossus + "L4" flash cache | Hot data on SSD, rest on HDD; placement uses metadata hints from apps |
| Wide-column | **Bigtable** | Sorted tablets, auto-split, Colossus-backed |
| Global SQL | **Spanner** | Paxos per split + TrueTime; multiple exabytes; migrated to a new columnar storage engine live |
| Analytics | **Dremel / BigQuery** (Capacitor columnar format, separation of storage & compute) | Serverless PB scans |
| Compute | **Borg** (ancestor of Kubernetes) | Cluster scheduler for everything |
| Coordination | **Chubby** | Paxos lock service |

**Lesson:** a single storage substrate (Colossus) with scalable metadata, reused by every higher system.

## Meta

| Layer | System | Key facts |
|---|---|---|
| Storage | **Tectonic** | Exabyte-scale DFS; each cluster serves an entire data center; consolidated blob storage + data warehouse (both store exabytes); metadata disaggregated and hash-partitioned over ZippyDB; per-tenant optimizations (replication vs RS encoding) |
| Fleet | Hundreds of exabyte-scale storage clusters (2026) | Serve Facebook, Instagram, Meta AI, Ads, warehouse, databases |
| AI training I/O | Tectonic block layer + NFS-like interface | Llama trained directly over Tectonic; AI storage blueprint for faster frontier-model cadence |
| Social graph | **TAO** | Objects + associations, cache tiers over MySQL |
| KV | **ZippyDB** | Paxos-replicated RocksDB KV |
| Logs | **Scribe / LogDevice** | Durable log ingestion |
| Query | **Presto** (born at Meta), Spark | Warehouse queries on Tectonic |

**Lesson:** consolidate many specialized systems into one multi-tenant substrate to recover stranded capacity, then let tenants specialize through client configuration.

## Microsoft

| Layer | System | Key facts |
|---|---|---|
| Internal big data | **Cosmos** + **SCOPE** | Exabyte-scale storage; serverless jobs; hundreds of thousands of SCOPE jobs across hundreds of thousands of machines; reads/writes hundreds of PB per day; jobs with millions of containers; 12× server, 188× logical data and 108× job growth over a decade |
| Public storage | **Azure Storage** (stamps: front-ends, partition layer, stream layer), **ADLS Gen2** (from Cosmos lineage) | LRC erasure coding; geo-replication between stamps |
| Global DB | **Cosmos DB** | 5 consistency levels; multi-region writes with LWW/custom merge |
| Analytics | Synapse/Fabric, Azure Data Explorer (Kusto) | Logs/telemetry at PB scale |

**Lesson:** a declarative SQL-like language (SCOPE) on a shared exabyte store let nearly every Microsoft business unit share data. Efficiency ("pennies per TB processed") became the main engineering goal.

## Amazon

| Layer | System | Key facts |
|---|---|---|
| Object storage | **S3** | 500 trillion objects, 200M requests/s, across 39 regions and 123 AZs (2026); ShardStore log-structured storage on drives; customers' data spread across millions of drives so the fleet absorbs load and repairs |
| KV | **DynamoDB** | Multi-Paxos partitions, adaptive capacity; global tables MREC/MRSC |
| Relational | **Aurora** | Log-is-the-database; 6-way storage quorum; Global Database |
| Distributed SQL | **Aurora DSQL** | Active-active, strong multi-region (2025) |
| Resilience doctrine | Cells, static stability, shuffle sharding | Builders' Library |

**Lesson:** at sufficient scale, **aggregation decorrelates** workloads. Bursty individual tenants add up to smooth fleet demand, so efficiency rises as the system grows.

## Netflix

| Layer | System | Key facts |
|---|---|---|
| Online data access | **Data Gateway** + **KV DAL** | Abstraction (HashMap<String, SortedMap<Bytes,Bytes>>) over Cassandra, EVCache, DynamoDB, RocksDB; client-generated idempotency tokens; chunking, pagination, SLO-aware responses |
| Cassandra fleet | — | Busiest cluster ~1.8M reads/s and ~4.9M writes/s (InfoQ talk) |
| Other abstractions | TimeSeries, Distributed Counter, WAL, Graph | Built on the same gateway |
| Lakehouse | S3 + **Iceberg** + Trino/Spark/Flink | 1+ EB warehouse, millions of Iceberg tables, 10+ PB/day ingested (2024) |
| Resilience | Chaos engineering, regional evacuation | Active-active across AWS regions |

**Lesson:** put a **data abstraction layer** between thousands of services and the databases so storage engines can change underneath without app rewrites.

## LinkedIn

| Layer | System | Key facts |
|---|---|---|
| Streams | Kafka → **Northguard** + **Xinfra** | 32T records/day, 17 PB/day, 400K topics, 150+ clusters, 10K+ nodes; Northguard shards metadata across Raft-backed vnodes, stripes logs, self-balances; Xinfra virtual topics span both systems for migration |
| Analytics | Pinot, Samza, Brooklin | Real-time OLAP; stream processing; 4T+ messages/day via Brooklin |
| Storage | Espresso (on MySQL), Venice (derived data) | |

**Lesson:** even the creator of Kafka hit a **metadata and rebalancing** wall. The fix was sharded metadata and a virtualization layer for migration.

## Uber

| Layer | System | Key facts |
|---|---|---|
| Online storage | **Docstore** on MySQL + CacheFront | Tens of PB, tens of millions req/s, 40M+ cached reads/s |
| Ledger | **LedgerStore** | Trillions of indexes, PB-scale index storage |
| Batch lake | HDFS → **GCS** | ~1.5 EB across two on-prem regions; 500K+ Presto queries, 370K+ Spark apps daily; migration via HDFS-compatible connector + path translation + DataMesh ownership mapping |
| Streams | Kafka (very large fleet), Flink, Pinot | Real-time marketplace |

**Lesson:** moving an exabyte to the cloud is mostly a **metadata, ownership and quota** project.

## Cross-company patterns (memorize these)

1. **One shared storage substrate**, many engines on top (Colossus, Tectonic, Cosmos, S3).
2. **Metadata in a scalable consistent KV**, sharded; data path bypasses metadata path.
3. **Erasure coding** for capacity; replication only for hot/small/metadata.
4. **Abstraction layers** (Netflix DAL, Uber Docstore, LinkedIn Xinfra) to decouple apps from engines and make migrations survivable.
5. **Open/columnar formats** for analytics; incremental processing; aggressive deletion.
6. **Cells, static stability, chaos testing** for resilience.
7. **Efficiency as a product goal** at EB scale: utilization, tiering, consolidation.
8. **Virtualization for migration** (Xinfra virtual topics, path translation, logical sharding).

## What this means for you

You won't build Colossus. You will build the same **shapes** smaller: an abstraction layer over your datastores, a metadata catalog, a tiering policy, cells, and a migration layer. When you hire for "principal", these are the conversations.

## Interview angle

"How does Google/Meta store exabytes?" → substrate + sharded metadata + EC + tiering + client-side intelligence. Then apply it to the problem at hand.

## Check yourself

:::quiz
```yaml
- q: "What common move did Google (Colossus) and Meta (Tectonic) make to scale storage to exabytes?"
  options: ["Bigger single master", "Disaggregated, sharded metadata in a scalable KV", "Triple replication only", "No metadata"]
  answer: 1
  why: "Metadata scale was the limit; moving it to Bigtable/ZippyDB removed the bottleneck."
- q: "Why did LinkedIn build Xinfra alongside Northguard?"
  options: ["Encryption", "Virtual topics spanning Kafka and Northguard enable gradual migration", "Compression", "Billing"]
  answer: 1
  why: "Clients migrate transparently without a flag day."
```
:::

## Sources

See frontmatter.
