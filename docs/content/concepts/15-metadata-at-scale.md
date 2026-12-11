---
title: Metadata at scale — the real bottleneck of every exabyte system
slug: metadata-at-scale
track: concepts
order: 15
level: principal
minutes: 55
summary: Data scales out easily; metadata (names, locations, schemas, partitions, offsets, permissions) does not. How GFS→Colossus, HDFS NameNode, Tectonic, Kafka→Northguard, Iceberg catalogs and S3 solved it, and how to design metadata for 1000× growth.
visuals: [metadata-scaling]
tags: [metadata, filesystems, catalogs, kafka, iceberg, exabyte]
sources:
  - { title: "A peek behind Colossus, Google's file system", url: "https://cloud.google.com/blog/products/storage-data-transfer/a-peek-behind-colossus-googles-file-system", year: 2021 }
  - { title: "Facebook's Tectonic Filesystem: Efficiency from Exascale", url: "https://www.usenix.org/conference/fast21/presentation/pan", year: 2021 }
  - { title: "LinkedIn Northguard & Xinfra (InfoQ)", url: "https://www.infoq.com/news/2025/06/linkedin-northguard-xinfra", year: 2025 }
  - { title: "Running Trino at Exabyte-Scale (Netflix)", url: "https://trino.io/assets/blog/trino-summit-2024/trino-summit-2024-netflix.pdf", year: 2024 }
  - { title: "Google storage architecture and challenges (GFS lessons)", url: "https://cloud.google.com/files/storage_architecture_and_challenges.pdf", year: 2010 }
updated: 2026-12-11
---

## Why you're reading this

You can always add disks. But every file, object, partition, topic, table snapshot and permission is a **metadata record**, and metadata has to be consistent, queryable and fast. GFS hit its wall at roughly 50M files and 10 PB because a single master held all metadata in RAM. Kafka at LinkedIn hit its wall at 150 clusters and 400K topics because each cluster's controller was centralized. Iceberg lakes slow down when manifests grow into millions of entries. **At exabyte scale, the metadata design matters more than the data design.**

## Where it shows up — the pattern across generations

| System | Gen 1 (centralized) | Wall | Gen 2 (sharded metadata) |
|---|---|---|---|
| Google file system | GFS single master | ~50M files, ~10 PB per cluster | **Colossus**: metadata in Bigtable via horizontally scalable curators; >100× larger clusters; several filesystems > 10 EB |
| Hadoop | HDFS NameNode (heap-bound) | ~hundreds of millions of files | HDFS Federation, Router-based federation; Ozone (SCM + OM on Raft) |
| Meta | Haystack/f4/HDFS per use case | Tens of PB per cluster, stranded capacity | **Tectonic**: metadata disaggregated into name/file/block layers, each hash-partitioned over ZippyDB (Paxos KV); exabyte clusters per data center |
| Kafka | ZooKeeper + single active controller; KRaft still one controller quorum per cluster | Topic/partition counts per cluster; 150 clusters to manage | **Northguard**: metadata sharded across many Raft "vnodes", log striping; self-balancing |
| Object storage | Single index per bucket | Prefix hot spots | S3 auto-partitions its index by key prefix (scales request rate per prefix) |
| Lakehouse | Hive Metastore + directory listings | Millions of partitions, slow listing | Iceberg/Delta: metadata files + manifests + catalog (REST/Unity/Polaris); then **metadata compaction, caching, server-side planning** |

:::visual{id="metadata-scaling" caption="Grow files 1000×: single master RAM fills; switch to partitioned metadata in a KV store; see throughput scale with shards."}
:::

## Who does it for you

| Where | Status |
|---|---|
| S3/GCS/Azure Blob object index, DynamoDB partition maps, Spanner directories | 🟢 |
| Glue Catalog / Unity Catalog / BigLake / Polaris / S3 Tables (managed Iceberg + automatic compaction) | 🟢/🟡 |
| Kafka/MSK partition counts per cluster, topic sprawl | 🟡 |
| Your own: tenant→cell maps, shard directories, feature-store registries, vector index catalogs, agent run indexes | 🔴 |

## How it works — design principles

1. **Separate control (metadata) from data paths.** Clients fetch locations once, then talk to data servers directly (GFS/Colossus D servers, Tectonic block servers).
2. **Partition metadata by a stable key** (directory id, table id, topic id, tenant), stored in a scalable consistent KV (Bigtable, ZippyDB, FoundationDB (Snowflake's metadata), Spanner, TiKV).
3. **Layer it**: namespace → file/object → chunk/block. Each layer scales independently (Tectonic).
4. **Make metadata operations cheap & batched**: append-only data with few metadata changes; large files/objects (256 MB–1 GB) instead of billions of tiny ones; pack small objects.
5. **Cache aggressively, with versions**: clients cache locations with generation numbers and refetch on mismatch.
6. **Compaction is a metadata operation too**: Iceberg manifest rewriting, snapshot expiry, orphan cleanup.
7. **Tenancy and quotas live in metadata**: per-tenant limits on objects, partitions and listing rate protect the metadata service.

## When you must build it yourself

- **Your data volume multiplies object counts**: e.g. agent traces as billions of tiny objects. You must batch them into larger files (log-structured, columnar) with a separate index.
- **Multi-cloud or multi-region lakes**: no single managed catalog spans all; you federate.
- **Custom serving stores** (vector, feature, time-series) above object storage need their own manifest/segment metadata (LanceDB, Turbopuffer, WarpStream all have a metadata layer of their own).
- **Org scale**: 100K+ tables and 10K+ users need ownership, lineage and access metadata (Uber built DataMesh to map data ownership onto cloud buckets and IAM during its 1.5 EB move to GCS, because cloud quotas and IAM limits forced it).

## Where the cloud falls short

Cloud limits are usually **metadata limits**: buckets per account, IAM policy sizes, partitions per table, topics per cluster, request rates per prefix, Glue partition API rates, list operation costs. At EB scale you design around these limits from day one.

## How the giants did it

See table. Additional: Netflix runs millions of Iceberg tables with its own metadata services (Metacat); Microsoft Cosmos stores exabytes with SCOPE jobs that read/write hundreds of PB/day, and its metadata and job scheduling are as engineered as its storage.

## AI & agentic angle

- **Agent run metadata**: billions of runs × steps × artifacts. Keep a small, indexed **run catalog** (run_id, tenant, status, cost, pointers) in a scalable KV/SQL store, and put bulky traces in columnar files. Never store each step as an object.
- **Vector index catalogs**: per-tenant index segments, versions and embedding-model ids form a metadata service that must support atomic swaps (re-embed → build new index → flip pointer).
- **Training datasets**: manifest-based dataset versions (Iceberg/Delta/Lance) make "which exact shards trained model v7" a metadata query.
- **Model registry** is metadata with strong consistency needs (see Concepts 02).

## Failure modes

Billions of tiny files; listing-based discovery; manifest bloat from streaming commits; a single catalog DB for the whole company; metadata service without quotas, so one tenant's crawler takes everyone down.

## Interview angle

In any PB-scale design, say what the metadata is, how big it is (objects × bytes), where it lives, and how it's partitioned. That separates architects from box-drawers.

## Check yourself

:::quiz
```yaml
- q: "What primarily limited GFS cluster scale?"
  options: ["Disk bandwidth", "Single master holding all metadata", "Network", "Replication factor"]
  answer: 1
  why: "Colossus moved metadata into Bigtable, scaling >100× beyond the largest GFS clusters."
```
:::

## Connections

Prerequisites: Concepts 02, 09. Used in: SD 09, SD 18, SD 19; AI 01.

## Sources

See frontmatter.
