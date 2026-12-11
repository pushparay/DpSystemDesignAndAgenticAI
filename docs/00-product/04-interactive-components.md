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

---

## Concepts track visuals (added 2026-12-11)

Every concept visual also renders a **ResponsibilityBadge** row (🟢 Managed / 🟡 Configure / 🟠 Assemble / 🔴 Build) for AWS, GCP, Azure, sourced from the lesson's "Who does it for you" table.

### `maglev-table`
- **Purpose:** O(1) consistent-hash lookup with minimal disruption.
- **Controls:** backends (3–12), table size M (prime: 13, 31, 65537 shown scaled), remove/add backend.
- **Visual:** per-backend permutation lists filling a row of M slots round-robin; on removal, highlight changed slots; metric "% entries changed" and per-backend share.

### `kv-aware-routing`
- **Purpose:** LLM prefix/KV-cache affinity vs load balance.
- **Controls:** replicas (2–16), request mix (% sharing each of K system prompts, Zipf), policy: round-robin | prefix-hash | prefix-hash+bounded-load(ε) | KV-index scoring (overlap × w1 − queue × w2).
- **Metrics:** cache hit rate, mean/p95 TTFT (prefill cost ∝ uncached tokens), max replica load, throughput.
- **Tests:** deterministic seeds; bounded-load never exceeds (1+ε)·avg.

### `multi-paxos-log`
- Slots 1..n across 3–5 acceptors; leader proposes, acceptors accept, commit index advances on majority; apply to a key-value state machine panel. Fail an acceptor; fail the leader → new ballot.

### `consensus-latency-map`
- World map with draggable replica pins (3 or 5); client region selector; computed commit latency = RTT(leader→2nd-closest of majority); readouts for tolerated failures (AZ/region). Uses a static RTT matrix (data/rtt.yaml, approximate public numbers).

### `chain-replication`
- Head → middle → tail; writes propagate; reads at tail; kill middle → chain repair animation.

### `aurora-quorum`
- 6 storage segments in 3 AZs; write 4/6, read 3/6; buttons: fail AZ, fail AZ+1; show what still works; redo-log records flowing instead of pages.

### `clock-skew`
- Two nodes with adjustable drift/offset; concurrent writes; resolution policy: LWW (wall clock) | HLC | version vector; show winner and lost write.

### `vector-clock-sim`
- Three replicas; send writes and merges; vector shown per version; dominance vs concurrency highlighted; siblings panel.

### `2pc-vs-saga`
- Same checkout steps; mode 2PC (coordinator, prepare/commit, coordinator crash → blocked locks) vs orchestrated saga (steps + compensations). Fail any step at any phase.

### `outbox-relay`
- Service writes state + outbox row in one txn; relay polls/CDC publishes; consumer with dedup table; crash points: after commit, after publish, after consume.

### `fencing-token`
- Lock service grants tokens 33 → 34; client A pauses (GC slider) past lease; B writes with 34; A's late write with 33 rejected by storage. Toggle "storage checks token" off to show corruption.

### `swim-gossip`
- 20–200 nodes; periodic random ping, indirect ping via k; suspicion → confirm; piggybacked updates spreading; metrics: detection time, false positives, messages/node/s.

### `gray-failure`
- Node passes /health but fails X% of real requests; compare active health checks vs passive outlier detection (eject after N consecutive 5xx or latency z-score) with max-ejection %.

### `lww-loss`
- Two regions add different items to one cart concurrently; LWW result loses one; switch to OR-Set and both survive.

### `crdt-merge`
- three replicas apply ops offline (G-counter, OR-set, text RGA); reconnect in random order; converge; show tombstones.

### `erasure-coding`
- Object split into k data + m parity fragments placed across disks/racks/AZs; kill fragments; reconstruct; compare overhead and repair reads vs 3× replication; LRC toggle (local groups).

### `durability-calculator`
- Inputs: drives, AFR, repair time (hours), k, m, placement domains; output: annual loss probability → "nines" (Markov approximation in `logic.ts`, unit-tested against known values).

### `bloom-hll-playground`
- Bloom: bits m, hashes k, inserts n → FPR curve live; HLL: registers p, stream of ids → estimate vs true; merge two sketches.

### `idempotency-key-flow`
- Client → server with key; timeline of first attempt (timeout after side effect), retry returns stored response; concurrent duplicate → 409; different body same key → 422.

### `p2c-vs-random`
- N servers, heterogeneous request sizes; algorithms random | round-robin | P2C | least-outstanding (global view); histogram of queue lengths; p99 latency.

### `global-routing`
- World map; users by region; regions with health; DNS failover (TTL slider, % resolvers honouring TTL) vs anycast global LB; time-to-recover chart.

### `admission-control`
- load ramp 50%→300%; policies none | token bucket | concurrency limit | adaptive gradient | queue-time shedding with priorities; goodput vs offered load curve.

### `retry-storm`
- 3-layer call chain, each with retries; dependency slows; amplification counter; toggles for jitter, budgets, circuit breaker, single-layer retry.

### `merkle-sync`
- Two replicas with N buckets; introduce d differences; compare top-down; count hashes exchanged vs full scan.

### `metadata-scaling`
- Single master RAM bar fills as files grow 1×→1000×; switch to sharded metadata on KV (shards slider); ops/s capacity line; small-file vs large-file toggle.

### `outage-cascade`
- Dependency graph (DNS → regional KV → instance launch control plane → LB health checks → customer services); trigger "empty DNS record"; propagate failures over time; toggles: static stability (pre-provisioned), cached DNS/config, cells, retry budgets; survivors highlighted. Narrative modelled on the Oct 2025 us-east-1 post-incident summary (no logos).

---

## System Design 17–19 visuals

### `responsibility-matrix`
- Grid: building blocks × (single-AZ, multi-AZ, multi-region, multi-cloud) with 🟢🟡🟠🔴; click a cell → drawer with "behind the scenes", AWS/GCP/Azure names, published numbers with source/year.

### `build-vs-buy-curve`
- X: scale (10 TB → 10 EB, log); Y: monthly TCO; curves: managed, self-run OSS, custom; inputs: $/TB, team size & cost, ops overhead; crossover markers; uncertainty bands.

### `hyperscaler-stack-compare`
- Columns Google, Meta, Microsoft, Amazon, Netflix, LinkedIn, Uber; rows storage, metadata, DB, log, compute, analytics; each cell a card with key numbers + source year; highlight a pattern (e.g. "sharded metadata") across companies.

### `zb-cost-calculator`
- Inputs per SD 19 §2; outputs table + stacked bar per tier; preset buttons Phase A/B/C; formulas shown; values formatted with tabular numerals; unit tests for every formula.

### `axp-architecture`
- Layered diagram of SD 19; phase toggle (A/B/C) swaps components (e.g. managed Kafka → object-storage-native log); click a layer → drawer with responsibilities, numbers, build/buy, failure modes.

### `retention-funnel`
- Sankey: raw/day → dedup → compression → hot (TTL) → distilled warm → cold; sliders for ratios and TTLs; EB stored and $/month per tier.

### `agent-traffic-generator`
- In-browser AXP-Gen mini: archetypes, tenant Zipf, runs/s, error rate, shared-prefix probability; live meters: ingest MB/s (scaled), dedup ratio, avg segment size, catalog commits/s, queue depth, cost/hour. Seeded and deterministic.

### `crypto-shredding`
- Grid of segments colour-coded by data-subject key; delete one key → those blocks become "unreadable" instantly; compaction timeline physically reclaims later.

---

## AI 06 visuals

### `ai-primitives-map`
- 16×4 matrix (concepts × training/inference/RAG/agents); click → mechanism, failure without it, who provides it; links to concept page.

### `straggler-sim`
- N GPUs, step time = max(rank times) + comm; inject slow rank (%); toggles: straggler detection & replacement with hot spare; chart of step time and cluster utilization.

### `checkpoint-pipeline`
- GPU mem → host RAM → NVMe → object storage (async, erasure-coded) → manifest commit; timing bars; failure during upload → resume from last committed manifest.

### `agent-saga`
- Flight → hotel → payment steps as durable workflow; crash points; replay skips completed; compensation path; idempotency keys shown on each tool call.
