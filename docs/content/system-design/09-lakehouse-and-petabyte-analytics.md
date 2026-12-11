---
title: Lakehouse & petabyte analytics
slug: lakehouse
track: system-design
order: 9
level: advanced
minutes: 80
summary: Object storage, columnar files, open table formats (Iceberg, Delta, Hudi, Paimon), catalogs, query engines, compaction, partitioning/clustering, governance and cost at 1 PB → 1 EB.
prerequisites: [db-internals, streaming]
visuals: [lakehouse-layers, compaction]
tags: [lakehouse, iceberg, delta, parquet, spark, trino, petabyte, exabyte]
sources:
  - { title: "Running Trino at Exabyte-Scale Data Warehouse (Netflix, Trino Summit)", url: "https://trino.io/assets/blog/trino-summit-2024/trino-summit-2024-netflix.pdf", year: 2024 }
  - { title: "A technical leader's guide to open data architectures with Apache Iceberg (AWS)", url: "https://aws.amazon.com/data/resources/open-data-architecture-apache-iceberg-guide/", year: 2025 }
  - { title: "Apache Iceberg spec", url: "https://iceberg.apache.org/spec/", year: 2026 }
updated: 2026-12-11
---

## Learning goals
- Explain why PB-scale analytics lives on object storage + columnar files + a table format.
- Read an Iceberg table's metadata tree and explain snapshot isolation, time travel and pruning.
- Design partitioning, clustering, compaction and retention for 10+ PB/day ingest.
- Control cost: storage tiers, scan bytes, small files, egress.

## Intuition
Past a few hundred TB, **storage and compute must scale independently**. Object storage is cheap, durable and effectively unlimited, but it's just files. Table formats add the missing database features on top of those files: atomic commits, schema evolution, deletes and time travel. Engines then become interchangeable.

## Mechanics

### 1. Layers

:::visual{id="lakehouse-layers" caption="Bronze → silver → gold on object storage; click a table to see snapshot → manifest list → manifests → Parquet files; scrub the time-travel slider."}
:::

1. **Storage:** S3/GCS/ADLS (+ tiers: standard, infrequent, archive; S3 Express for hot).
2. **File format:** Parquet (default) / ORC; columnar, compressed (zstd/snappy), with row-group min/max stats; Lance for ML/vector-heavy data.
3. **Table format:** Iceberg (snapshot → manifest list → manifest files → data files; hidden partitioning; partition evolution; row-level deletes via delete files; branching/tagging), Delta Lake (transaction log `_delta_log` JSON + checkpoints; liquid clustering), Hudi (upsert-optimized; MoR/CoW), Paimon (streaming-first LSM tables).
4. **Catalog:** Iceberg REST catalog, AWS Glue, Unity Catalog, Polaris, Nessie (git-like), Hive Metastore (legacy).
5. **Engines:** Spark, Trino/Presto, Flink, Snowflake, BigQuery, Databricks, Athena, Redshift, StarRocks, DuckDB, ClickHouse (lake reads).
6. **Semantic/BI:** dbt, metrics layer, Looker/Superset/Power BI.
7. **Governance:** lineage (OpenLineage), access control (row/column masking), data contracts, quality (Great Expectations / Soda / dbt tests).

### 2. Making queries fast on PBs
- **Prune before scan:** partition pruning (e.g. `day`, `region`), file-level min/max, bloom filters, **clustering/sort order/Z-order** on high-selectivity columns.
- **File sizing:** 256 MB–1 GB target; thousands of tiny files kill planning and listing.

:::visual{id="compaction" caption="Streaming writes create small files; run compaction; watch planning time drop."}
:::

- **Compaction & maintenance:** rewrite small files, expire snapshots, remove orphan files, rewrite manifests. At Netflix scale, deletes are almost as large as ingest (10+ PB ingested, 9+ PB deleted per day reported in 2024). Retention is a first-class pipeline.
- **Pre-aggregation:** gold tables, materialized views, cubes in Pinot/Druid for interactive dashboards.
- **Caching:** engine-side SSD caches (Alluxio, Trino/Starburst cache, Databricks disk cache).

### 3. Ingest patterns
- Batch ELT (hourly/daily) via Spark/dbt.
- Streaming upserts via Flink/Spark → Iceberg/Hudi/Paimon (minutes latency); CDC from OLTP with MERGE.
- **Incremental processing:** process only new snapshots/partitions (Netflix combined its Maestro workflow engine with Iceberg for incremental processing).

### 4. Reference numbers (Netflix, 2024 Trino Summit)
1+ EB warehouse; 3M+ Iceberg tables; largest table ~36 PB; 99.5%+ Iceberg adoption. Iceberg itself was created at Netflix in 2017 to fix Hive-table problems at PB scale and donated to Apache in 2018.

### 5. Cost model
| Line item | Lever |
|---|---|
| Storage | tiering, compression, TTL/retention, dedup, delete unused tables (lineage tells you) |
| Compute (scan) | pruning, clustering, materialized aggregates, right-sized clusters, spot |
| Requests (GET/LIST) | larger files, manifest caching |
| Egress / cross-region | process in-region, replicate only gold |

## Scale ladder
:::scale-ladder
```yaml
- { rung: "≤10 TB", do: "Managed warehouse (BigQuery/Snowflake/Redshift Serverless) or DuckDB/MotherDuck; dbt" }
- { rung: "10 TB–1 PB", do: "Lakehouse with Iceberg/Delta, one catalog, Spark+Trino, compaction jobs, data contracts" }
- { rung: "1–100 PB", do: "Streaming ingest, incremental processing, automated table maintenance service, cost attribution per team" }
- { rung: "100 PB–1 EB", do: "Custom metadata services, multi-region lakes, tiered/erasure-coded storage, aggressive lifecycle deletion, platform org" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Managed warehouse | Small data team, speed to insight | PB scale with multi-engine needs (cost/lock-in) |
| Iceberg | Multi-engine, vendor neutrality | All-in Databricks with Delta features you need |
| Delta | Databricks-centric | Need many non-Spark engines (UniForm narrows the gap) |
| Hudi / Paimon | Heavy upserts / streaming tables | Simple append analytics |
:::

## Failure modes
Small-file explosion; un-expired snapshots growing metadata; one giant table scanned by every dashboard; PII copied into 40 derived tables (deletion requests become impossible); no ownership → orphan PBs.

## Interview angle
- **Architect:** design the 10 PB/day pipeline end to end: ingest, dedup, table layout, maintenance, serving.
- **Director:** platform build vs Snowflake/Databricks/BigQuery spend; chargeback; governance org.

## Check yourself
:::quiz
```yaml
- q: "What gives an Iceberg table atomic commits on top of plain object storage?"
  options: ["S3 transactions", "Swapping the current metadata pointer in the catalog atomically", "Parquet footers", "Locks on every file"]
  answer: 1
  why: "A commit writes new metadata and atomically swaps the table's pointer in the catalog."
```
:::

## Sources
See frontmatter.
