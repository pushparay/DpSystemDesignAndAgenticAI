---
title: Storage engines & database internals
slug: db-internals
track: system-design
order: 3
level: advanced
minutes: 70
summary: B+trees vs LSM trees, WAL, MVCC, indexes, isolation levels, row vs column storage, compute-storage separation. Why each database behaves the way it does.
prerequisites: [foundations]
visuals: [btree-vs-lsm]
tags: [btree, lsm, wal, mvcc, isolation, columnar, storage]
sources:
  - { title: "Designing Data-Intensive Applications, ch. 3 & 7", url: "https://dataintensive.net/", year: 2017 }
  - { title: "Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases (SIGMOD)", url: "https://www.amazon.science/publications/amazon-aurora-design-considerations-for-high-throughput-cloud-native-relational-databases", year: 2017 }
  - { title: "The Log-Structured Merge-Tree (O'Neil et al.)", url: "https://www.cs.umb.edu/~poneil/lsmtree.pdf", year: 1996 }
updated: 2026-12-11
---

## Learning goals

- Predict a database's write/read/space behaviour from its storage engine.
- Explain WAL, checkpoints, MVCC and vacuum/compaction, and the operational pain each one causes at scale.
- Choose row vs columnar storage, and know when HTAP is real.
- Explain compute-storage separation (Aurora, Neon, AlloyDB, Snowflake) and why it changed scaling.

## Intuition

A database is **a log plus an index over that log**. Everything else (MVCC, replication, backups, CDC) is built from those two pieces. The index structure decides the workload the database is good at.

## Mechanics

### 1. Write-ahead log (WAL)
Before changing data pages, append the change to a sequential log and fsync it. On a crash, replay the log. The WAL is also **the replication stream** (Postgres streaming replication, MySQL binlog) and **the CDC source** (Debezium reads it). *Insight: replication, recovery and CDC are the same mechanism.*

### 2. B+tree (Postgres, MySQL/InnoDB, SQL Server, Oracle, most RDBMS)
- Balanced tree of fixed-size pages (8–16 KB). Point lookup = O(log n) page reads, usually 3–4 levels even for billions of rows. Hot upper levels stay in memory.
- **Update in place:** good read performance and predictable latency.
- Costs: random writes; page splits; fragmentation. Write amplification ≈ page size / row size on random updates.

### 3. LSM tree (RocksDB, Cassandra, ScyllaDB, HBase, Bigtable, LevelDB; also inside CockroachDB/TiKV/YugabyteDB via RocksDB/Pebble)
- Writes go to WAL + in-memory **memtable**; when full, flushed as an immutable sorted **SSTable**. Background **compaction** merges SSTables level by level.
- Reads check memtable → SSTables newest to oldest, using **bloom filters** to skip files.
- **Strengths:** very high write throughput (sequential I/O), good compression.
- **Costs:** read amplification (many files), compaction I/O spikes, tombstones (deletes are writes until compacted).
- Compaction strategies: **leveled** (better reads, more write amp), **size-tiered** (better writes, more space amp), **time-window** (time-series with TTL).

:::visual{id="btree-vs-lsm" caption="Insert 1,000 keys into each; compare write, read and space amplification."}
:::

**RUM conjecture:** you can optimize at most two of Read, Update and Memory/space overheads.

### 4. MVCC (multi-version concurrency control)
Writers create new row versions; readers see a snapshot as of their start, so **readers don't block writers**.
- Postgres stores old versions in the heap → needs **VACUUM**; at scale, autovacuum tuning, bloat and **transaction-ID wraparound** are real outage causes.
- MySQL/InnoDB and Oracle keep undo logs; long-running transactions bloat the undo/history list.
- Distributed SQL (Spanner, CockroachDB) uses timestamps (TrueTime / hybrid-logical clocks) as MVCC versions.

### 5. Isolation levels (what you actually get)

| Level | Prevents | Still allows | Defaults |
|---|---|---|---|
| Read committed | dirty reads | non-repeatable reads, lost updates, write skew | Postgres, Oracle, SQL Server |
| Repeatable read / snapshot | + non-repeatable reads | write skew (in SI implementations) | MySQL InnoDB (RR), Postgres RR = SI |
| Serializable (SSI / 2PL) | all of the above | — (cost: aborts/retries, locking) | CockroachDB, Spanner (strict), FoundationDB |

Practical patterns: `SELECT … FOR UPDATE`, optimistic concurrency with a version column, unique constraints as invariants, serializable for money with retry loops.

### 6. Indexes
- B-tree (equality/range), hash, GIN (arrays/JSONB/full-text), GiST/SP-GiST (geo), BRIN (huge append-only time tables; tiny), covering indexes (`INCLUDE`), partial indexes (`WHERE status='active'`), expression indexes.
- Each index multiplies write cost. At 10K writes/s, 10 indexes = 100K index writes/s.
- Vector indexes (HNSW, IVF, DiskANN): see AI track.

### 7. Row vs column storage
- **Row (OLTP):** fetch/update whole entities by key. Postgres, MySQL.
- **Column (OLAP):** scan few columns over billions of rows; compression 5–20×; vectorized execution. ClickHouse, Snowflake, BigQuery, Redshift, DuckDB, Parquet/ORC files.
- **HTAP:** one system for both (TiDB with TiFlash, SingleStore, AlloyDB columnar engine, Oracle in-memory, Postgres + columnar extensions). Useful for operational analytics on fresh data; big analytical estates still land in a lakehouse.

### 8. Compute-storage separation
- **Aurora:** ships only redo log records to a distributed storage layer (6 copies across 3 AZs, 4/6 write quorum); replicas share storage → fast failover, replicas without copying data, storage grows to very large volumes.
- **Neon / Databricks Lakebase, AlloyDB, Azure HorizonDB-style designs:** page servers + safekeepers, branching, scale-to-zero.
- **Snowflake / BigQuery / Iceberg engines:** data on object storage, elastic stateless compute.
- *Insight:* separating storage from compute makes **storage capacity** and **read scaling** elastic. **Single-writer throughput** is still the hard limit unless the engine is natively distributed.

## Scale ladder

:::scale-ladder
```yaml
- { rung: "≤1 TB", bottleneck: "Bad queries, missing indexes", fix: "EXPLAIN, indexes, pooling" }
- { rung: "1–10 TB", bottleneck: "Vacuum/bloat, index builds, backup/restore time", fix: "Partitioning by time, CONCURRENTLY builds, PITR from snapshots" }
- { rung: "10–100 TB", bottleneck: "Single-writer WAL throughput, replica lag", fix: "Sharding or distributed SQL; LSM stores for append-heavy" }
- { rung: "PB", bottleneck: "Row stores uneconomic for analytics", fix: "Columnar files on object storage + lakehouse" }
```
:::

## Trade-offs

:::tradeoffs
| Engine | Pick when | Avoid when |
|---|---|---|
| B+tree RDBMS | Mixed OLTP, rich queries, constraints | Sustained 100K+ writes/s per node, append-only firehose |
| LSM KV / wide-column | Write-heavy, time-series, messages, known access paths | Ad-hoc queries, heavy secondary indexes, many deletes |
| Columnar | Aggregations over billions of rows | Point updates, high-concurrency OLTP |
:::

## Failure modes

- Postgres XID wraparound forces a read-only emergency (Figma reported seeing early signs at scale before sharding).
- LSM compaction falls behind → read latency climbs, disk fills.
- Long transactions pin MVCC snapshots → bloat everywhere.
- Adding an index without `CONCURRENTLY` locks a hot table.

## Interview angle

- **Architect:** "Why Cassandra for messages but Postgres for orders?" → access patterns + engine behaviour, not brand.
- **EM:** operational load of each engine (vacuum tuning, compaction, upgrades), and who on-call owns it.

## Check yourself

:::quiz
```yaml
- q: "Why do LSM-based stores handle write-heavy workloads well?"
  options: ["They update pages in place", "They convert random writes into sequential appends and batch merges", "They skip the WAL", "They store data only in memory"]
  answer: 1
  why: "Memtable + immutable SSTables + compaction turn random writes into sequential I/O."
- q: "Aurora read replicas can be added quickly because…"
  options: ["They copy data in parallel", "They share the distributed storage volume", "They use logical replication", "They are read-only caches"]
  answer: 1
  why: "Compute nodes share one storage layer; replicas only need to apply log for cached pages."
```
:::

## Sources

See frontmatter.
