# Interactive Components & Visuals Spec

Every visual lives in `components/visuals/<id>/` with `logic.ts` (pure, seeded, unit-tested) and `index.tsx` (SVG + motion). Every visual has: **purpose** (the one insight that should click), **controls**, **states**, **timeline**, **reduced-motion fallback**, **tests**.

Shared primitives: `<Diagram>` (SVG canvas with zoom/pan, glyph set), `<Edge animatedPacket>`, `<Node status="idle|active|failed|lagging">`, `<RegionBox>`, `<Controls>` (play/pause/step/reset/seed), `<MetricTicker>` (tabular numbers that tween).

---

## Global

### `ScaleSlider` (global context)
- **Purpose:** one control that re-frames every lesson at a given order of magnitude.
- **Stops:** `1K · 10K · 100K · 500K · 1M · 10M · 100M · 1B users` and a linked data axis `10GB · 100GB · 1TB · 10TB · 100TB · 1PB · 10PB · 100PB · 1EB`. User may unlink the axes (a small-user, huge-data system like logging/IoT is common).
- **Derived metrics** (shown as tickers): peak QPS (assume DAU = 20% of users, 20 req/user/day, peak = 5× avg, overridable), write QPS (10% default), storage/year, egress/month, rough monthly infra cost band.
- **Effect:** emits `scale` to context; `:::scale-ladder` highlights the matching row; `scale-morph` visuals re-layout.

### `scale-morph` — Reference architecture that evolves
- **Purpose:** *see* the architecture grow piece by piece.
- **States (keyed to slider):**
  1. 1K–10K: client → single VM (app + Postgres), nightly backup.
  2. 100K: LB → 2 stateless app nodes → managed Postgres (Multi-AZ) + object storage + CDN.
  3. 500K–1M: + Redis cache, + 1–3 read replicas, + queue (SQS/Kafka-lite) for async jobs, + search index.
  4. 10M: services split by domain, connection pooler, CDC → warehouse, autoscaling groups, multi-AZ everything, feature flags.
  5. 100M: functional partitioning (separate DBs per domain), horizontal sharding of the hottest table, Kafka backbone, stream processing, lakehouse, cell-based deploys, 2 regions (active-passive).
  6. 1B: active-active multi-region, global routing (GeoDNS/anycast), geo-partitioned data, distributed SQL or sharded KV for core entities, tiered storage, exabyte lakehouse, dedicated platform teams.
- **Animation:** new nodes fade+scale in from their parent; edges draw on; removed components ghost out (30% opacity, strike) with a tooltip "replaced by …".
- **Click a node:** side panel — why it appears at this rung, what breaks without it, options (OSS / AWS / GCP / Azure).
- **Reduced motion:** crossfade between static frames.

---

## Foundations

### `latency-ladder`
- **Purpose:** feel the 6 orders of magnitude between L1 cache and a cross-continent round trip.
- **Controls:** toggle "humanized" (scale so 1 ns = 1 s).
- **Visual:** horizontal log-scale bars; hover shows number + humanized equivalent.

### `envelope-calc`
- **Purpose:** practise back-of-the-envelope estimation.
- **Inputs:** users, DAU %, actions/user/day, payload size, read:write ratio, retention, replication factor, peak factor.
- **Outputs:** avg & peak QPS, bandwidth, storage/day/year (raw and replicated), # nodes at given per-node capacity. Show the formula with substituted numbers (KaTeX).
- **Tests:** formula unit tests with known answers.

### `cap-pacelc-explorer`
- **Purpose:** CAP is about partitions; PACELC adds the everyday latency-vs-consistency trade.
- **Visual:** two regions, a link you can cut. Choose CP or AP behaviour; send writes; see either errors (CP) or divergent values (AP). With link healthy, slider "sync vs async replication" shows write latency vs staleness.

---

## Storage & databases

### `btree-vs-lsm`
- **Purpose:** why LSM trees win at write-heavy and B-trees at read-heavy/update-in-place.
- **Left:** B+tree; inserting a key walks root→leaf, page splits animate.
- **Right:** LSM: write → WAL + memtable → flush to L0 SSTable → compaction merges into L1/L2; read checks memtable, bloom filters, levels.
- **Metrics:** write amplification, read amplification, space amplification counters per operation.

### `db-atlas` (page component)
- Data from `data/databases.yaml` (seeded from lesson 04).
- Filters: data model, consistency, scale ceiling, managed availability, license, workload (OLTP/OLAP/HTAP/search/vector/time-series/graph/stream).
- Compare up to 4 → radar chart (scale, latency, consistency strength, ops simplicity, cost efficiency, ecosystem) + detail table.
- "Pick for me" wizard: 6 questions → ranked shortlist with reasons.

---

## Partitioning & replication

### `consistent-hash-ring`
- **Purpose:** adding a node moves only ~1/N of keys; vnodes smooth hotspots.
- **Controls:** add/remove node, vnodes per node (1→256), key count, skew (zipf s).
- **Metrics:** % keys moved, load std-dev per node.

### `shard-split`
- **Purpose:** online resharding: logical shards → physical hosts, split + move with dual-write/backfill/cutover.
- **Timeline:** 1) 16 logical shards on 2 hosts, 2) add host, 3) copy snapshot, 4) stream changes (CDC), 5) verify checksums, 6) brief write pause / fence, 7) flip routing map, 8) cleanup.

### `hot-partition`
- Zipfian traffic on hash vs range partitioning; celebrity key; mitigations (key salting, write sharding, caching, request coalescing) toggle-able.

### `quorum-sim`
- **Purpose:** N, R, W and why R + W > N gives overlap.
- **Controls:** N (3/5), R, W, fail nodes, network delay, sloppy quorum + hinted handoff toggle.
- **Visual:** write lands on W nodes (version vector shown), read contacts R nodes, read-repair animation.

### `raft-election`
- Leader heartbeat, timeout, candidate, votes, log replication, commit index. Kill leader button; partition button (minority side cannot commit).

### `multi-region-topologies`
- Tabs: **active-passive** (async → RPO>0), **active-active with home region per user** (geo-partition), **active-active multi-writer with conflict resolution** (LWW / CRDT), **consensus across regions** (Spanner/DSQL-style: commit latency = inter-region RTT).
- For each: write path animation, a "fail region" button, and readouts: write latency, RPO, RTO, consistency.

### `replication-lag`
- Primary + 3 replicas; replica lag slider; user writes then reads from a replica → shows stale read; toggle fixes: read-your-writes via primary pinning for N seconds, LSN/GTID wait, sticky sessions.

---

## Caching & app layer

### `cache-stampede`
- Hot key expires → 1000 concurrent misses hit DB. Toggle mitigations: request coalescing (single-flight), probabilistic early refresh, stale-while-revalidate, lease tokens. Show DB QPS spike vs flat.

### `backpressure`
- Producer → bounded queue → consumer. Slider producer rate. Without backpressure queue grows to OOM; with: load-shed / 429 / pull-based.

### `cell-architecture`
- Users mapped to cells via router; inject a bad deploy into cell 3 → blast radius limited to that cell's %.

### `tail-latency`
- Fan-out to N backends with lognormal latency; show p50/p99 of the max. Toggle hedged requests, timeouts.

---

## Streaming & data platform

### `kafka-partitions`
- Topic with P partitions, keys → partitions, consumer group scaling (consumers > partitions are idle), rebalance animation, offsets and lag per partition.

### `exactly-once`
- Producer retries create duplicates → idempotent producer (PID + sequence) → transactional write + consumer offset commit in same txn → sink with idempotent upsert. Step-through.

### `cdc-flow`
- Postgres WAL / MySQL binlog → Debezium → Kafka → (a) search index (b) cache invalidation (c) lakehouse. Outbox pattern toggle.

### `lakehouse-layers`
- Bronze/silver/gold (medallion) on object storage; table format metadata (snapshot → manifest list → manifests → data files); time travel slider; query engine pruning files by partition + min/max stats.

### `compaction`
- Streaming writes create thousands of small files → query slow; compaction job merges; shows file count, avg file size, query planning time.

### `pg-scaling-path`
- The Postgres journey as a staircase: tune queries/indexes → connection pooling → vertical scale → read replicas → cache → partitioning (declarative) → functional split (vertical sharding) → horizontal sharding (proxy-based) → distributed SQL. Each step: what it buys, what it costs, real company that stopped there.

---

## AI systems

### `rag-pipeline`
- Ingest (parse → chunk → embed → index) and query (rewrite → hybrid retrieve → rerank → assemble context → generate → cite). Each stage clickable with latency/cost budget.

### `ann-index`
- 2D projection of vectors; HNSW layers with greedy search path; IVF clusters with nprobe slider; recall vs latency chart.

### `agent-loop`
- Plan → act (tool call) → observe → reflect loop, with budget meters (tokens, $, steps), guardrail checks, human-approval gate, memory read/write.

### `kv-cache`
- Prefill vs decode phases; KV cache growth per token; paged attention blocks (fixed-size pages, free list, fragmentation counter); prefix-cache hit reuses blocks.

### `continuous-batching`
- Requests of varied lengths join/leave the batch each decode step vs static batching; meters: GPU slot utilization, throughput (tokens/s), p95 TTFT. Toggle chunked prefill.

### `context-assembly`
- Token budget bar filled by system prompt, memory, retrieved chunks, tool results; overflow strategies (summarize, drop lowest score, hierarchical).

---

## Practice

### `MockRoom`
- Prompt card, 45-min timer with phase markers (requirements 5 / estimates 5 / high-level 10 / deep-dive 15 / trade-offs+wrap 10), Excalidraw canvas, notes, then reveal solution rung by rung and self-score against rubric (requirements, estimation, design, depth, trade-offs, communication, leadership signals).

### `Quiz`
- From `:::quiz`; stores results; SM-2 spaced repetition schedule in localStorage.
