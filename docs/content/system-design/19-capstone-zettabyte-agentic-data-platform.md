---
title: Capstone — designing an agent-era data platform from 1 PB/day to 1 EB/day (and toward zettabytes)
slug: capstone-zettabyte
track: system-design
order: 19
level: principal
minutes: 150
summary: End-to-end design of "AXP", a platform that ingests, stores, indexes, governs and serves the exhaust of billions of AI agent runs (traces, tool I/O, prompts, artifacts, memories, embeddings), at 1 PB/day → 100 PB/day → 1 EB/day. Includes envelope math, layer-by-layer design, build-vs-buy per layer, cost model, multi-region, deletion at EB scale, and a synthetic data generator to load-test it.
prerequisites: [scale-ladder, lakehouse, streaming, where-the-cloud-stops, hyperscaler-internals, concepts/metadata-at-scale, concepts/erasure-coding, concepts/sketches]
visuals: [zb-cost-calculator, axp-architecture, retention-funnel, agent-traffic-generator, crypto-shredding]
tags: [capstone, exabyte, zettabyte, agents, observability, lakehouse, cost, governance]
sources:
  - { title: "IDC: Beyond the Prompt — data and storage implications of GenAI", url: "https://www.idc.com/resource-center/blog/beyond-the-prompt-the-hidden-data-and-storage-implications-of-generative-ai/", year: 2026 }
  - { title: "Western Digital: Managing data at scale (IDC DataSphere/StorageSphere figures)", url: "https://blog.westerndigital.com/?p=33522", year: 2026 }
  - { title: "LinkedIn Northguard (InfoQ)", url: "https://www.infoq.com/news/2025/06/linkedin-northguard-xinfra", year: 2025 }
  - { title: "Netflix Trino at exabyte scale", url: "https://trino.io/assets/blog/trino-summit-2024/trino-summit-2024-netflix.pdf", year: 2024 }
  - { title: "Meta's AI storage blueprint at scale", url: "https://engineering.fb.com/2026/07/01/data-infrastructure/metas-ai-storage-blueprint-at-scale/", year: 2026 }
  - { title: "OpenTelemetry semantic conventions for generative AI", url: "https://opentelemetry.io/docs/specs/semconv/gen-ai/", year: 2026 }
updated: 2026-12-11
---

## 0. Why this capstone

Agents produce far more data than people do. One human chat turn is a few KB. One agent run can involve dozens of model calls with long contexts, tool calls returning pages, files, screenshots and code, plus retries, sub-agents, evaluations and memory writes. Every enterprise will want that exhaust for **debugging, audit, evaluation, cost control, compliance and training data**.

IDC's DataSphere forecast has the world generating **~274 ZB of data in 2026**, rising toward **~718 ZB by 2030**. Installed storage is only **~13 ZB in 2026** and is expected to double by 2030. **Most generated data is never stored.** At this scale the central design question is not "how do we store everything?" It is **"what do we keep, in what form, for how long, and who pays?"**

This capstone pulls in almost every lesson and concept on the site.

## 1. Requirements

**Product:** AXP (Agent eXhaust Platform), a multi-tenant platform for enterprises running agents.

Functional:
1. Ingest every agent run: spans (LLM calls, tool calls, retrieval, sub-agents), payloads (prompts, completions, tool I/O), artifacts (files, screenshots), memory writes, cost and latency metrics, evaluation results.
2. **Replay a single run** end to end within 2 s (debugging/audit).
3. **Fleet analytics**: cost/latency/error by tenant, agent, tool, model, over any window (seconds to minutes freshness).
4. **Semantic search** over runs ("find runs where the agent refunded > $500 without approval").
5. **Export curated datasets** for evals and fine-tuning (deduplicated, PII-safe, licensed).
6. **Governance:** per-tenant isolation, residency, retention, legal hold, right-to-erasure.

Non-functional:
- Ingest availability 99.99% (agents must never block on telemetry; local buffering).
- Durability of retained data: 11 nines in-region.
- Cost target: **< 5% of the tenant's agent compute spend**.
- Scale phases: **A = 1 PB/day**, **B = 100 PB/day**, **C = 1 EB/day** raw emitted.

## 2. Envelope math

:::visual{id="zb-cost-calculator" caption="Inputs: runs/day, spans/run, bytes/span, dedup ratio, compression, retention per tier, EC overhead, $/TB-month per tier, cross-AZ $/GB. Outputs: ingest TB/s, events/s, stored EB, drives, monthly cost."}
:::

| Quantity | Phase A (1 PB/day) | Phase B (100 PB/day) | Phase C (1 EB/day) |
|---|---|---|---|
| Ingest bandwidth | ~11.6 GB/s | ~1.16 TB/s | ~11.6 TB/s (~93 Tbps) |
| Events/s at 10 KB avg | ~1.2M | ~116M | ~1.16B |
| Raw per year (if kept) | 365 PB | 36.5 EB | 365 EB (~0.37 ZB) |
| Disk for 1 year raw at 1.4× EC, 30 TB HDDs | ~17K drives | ~1.7M drives | ~17M drives |
| Object storage at ~$21/TB-month (standard, list-price order of magnitude) for 1 EB kept | — | — | **~$21M per EB per month** |
| Deep archive at ~$1/TB-month | — | — | ~$1M per EB per month |
| Cross-AZ transfer if every byte crosses AZs once at ~$0.01/GB | ~$10K/day | ~$1M/day | **~$10M/day** |

Conclusions that drive the design:
1. **You cannot keep raw exhaust for long at Phase C.** Keep it for days, then **distill**.
2. **Cross-AZ replication of the ingest stream is unaffordable.** Write to object storage (which handles multi-AZ durability internally) or keep ingest AZ-local. Never use a broker that replicates every byte across AZs.
3. **Dedup and compression come first**: system prompts, tool schemas and retrieved documents repeat massively across runs. Content-address them once.
4. **Metadata volume** (runs, spans, objects) is the scaling limit, not bytes (Concepts 15).

## 3. Data model

| Entity | Size | Volume | Store |
|---|---|---|---|
| **Run** (tenant, agent, start/end, status, cost, cell, pointers) | ~1 KB | billions/day | Run catalog: sharded KV / distributed SQL, keyed by (tenant, run_id) |
| **Span** (ids, parent, type, timing, tokens, model, tool, cost, status) | 0.5–2 KB | 10–100 per run | Columnar (Parquet/Lance) in Iceberg tables partitioned by (tenant_bucket, day, hour) |
| **Payload** (prompt/completion/tool I/O text) | 1 KB–1 MB | per span | **Content-addressed blobs** (hash → chunk), packed into large segment files; spans reference hashes |
| **Artifact** (files, screenshots) | KB–GB | per run | Object storage, content-addressed, lifecycle-tiered |
| **Embeddings** (of distilled run summaries) | 1–4 KB | per run (not per span) | Tiered vector index (hot ANN + object-storage vectors) |
| **Rollups / sketches** (HLL, t-digest, counters) | bytes | per (tenant, agent, tool, minute) | Real-time OLAP (Pinot/ClickHouse/Druid) + lakehouse gold |
| **Policy records** (retention, legal hold, residency, keys) | small | per tenant/user | Strongly consistent store (consensus-backed) |

Use **OpenTelemetry GenAI semantic conventions** for span attributes so tenants can bring their own agent frameworks.

## 4. Architecture

:::visual{id="axp-architecture" caption="Click each layer for its responsibilities, scale numbers, build-vs-buy decision, and failure modes. Toggle phases A/B/C to see what changes."}
:::

```mermaid
flowchart LR
  subgraph Agent runtime
    SDK[AXP SDK: OTel GenAI spans, local buffer, redaction, sampling, content hashing]
  end
  SDK --> COL[Edge collectors per cell/AZ - stateless]
  COL --> LOG[(Regional ingest log - object-storage-native, AZ-local writes, sharded metadata)]
  LOG --> SP[Stream processors: dedup, enrich, distill, rollup, route]
  SP --> HOT[(Hot tier: raw columnar + payload segments, 3-7 days)]
  SP --> OLAP[(Real-time OLAP: rollups & sketches)]
  SP --> CAT[(Run catalog: sharded KV/SQL)]
  SP --> DIST[(Warm tier: distilled runs, 90 days-1 yr)]
  DIST --> VEC[(Tiered vector index over run summaries)]
  HOT --> CMP[Compaction & re-encoding service] --> COLD[(Cold/archive tier: compliance only)]
  CAT --> API[Query & replay API]
  HOT & DIST & OLAP & VEC --> API
  DIST --> CUR[Dataset curation: MinHash dedup, PII scrub, licensing] --> EXP[(Eval / fine-tune datasets)]
  GOV[(Policy & key service: retention, legal hold, residency, per-tenant/user keys)] -.-> SP & HOT & DIST & COLD & API
```

### 4.1 Emission (SDK), where the cheapest savings happen
- **Never block the agent**: async, bounded local buffer (memory + disk), drop-oldest-low-priority under pressure, with dropped-count metrics.
- **Content addressing**: hash large payload parts (system prompt, tool schema, retrieved doc). Send each hash once per collector per TTL; after that, send only the reference. Expected dedup on agent workloads: high (shared prefixes). Measure it.
- **Redaction at source**: PII detectors/regex/allowlists before data leaves the tenant's environment (configurable per tenant).
- **Sampling policy**: keep 100% of spans for errors, high-cost runs, policy-sensitive tools and eval runs; head-sample payloads of routine successes; always keep metrics.
- **Batching + zstd** with dictionaries trained per tenant/agent (big wins on repetitive JSON).

### 4.2 Edge collectors
Stateless, per cell and per AZ, autoscaled on bytes/s. They validate schema, enforce tenant quotas (token-bucket on bytes, Concepts 13), and attach cell/region metadata. Writes stay **in the same AZ**.

### 4.3 Regional ingest log
- **Phase A:** managed Kafka/MSK/Confluent with tiered storage, or Kinesis. The managed option is fine (🟢/🟡).
- **Phase B/C:** an **object-storage-native log** (WarpStream/Freight-style, or 🔴 in-house): brokers are stateless, batches are written as objects (multi-AZ durability comes from the object store, with no broker-to-broker cross-AZ replication), and **metadata (offsets, segment index) is sharded across consensus groups** (the Northguard pattern, Concepts 02/15). Trade-off: higher end-to-end latency (hundreds of ms) in exchange for a huge cost reduction.
- Partition by (tenant bucket, cell). Big tenants get dedicated partitions, small tenants are hashed (Concepts 01).

### 4.4 Stream processing (Flink-class, stateful)
- **Dedup** by (run_id, span_id) with windowed Bloom filters + keyed state (Concepts 10, 11).
- **Enrichment**: cost calculation from token counts × price table; tenant/agent metadata joins.
- **Rollups**: per-minute HLL (unique users/tools), t-digest (latency), counters (tokens, $). Written to real-time OLAP and to gold Iceberg tables. Dashboards never scan raw data.
- **Distillation** (the key Phase C move): for each finished run, produce a compact **run summary record**: outcome, key decisions, tools used, anomalies, cost, eval scores, and a short natural-language summary + embedding generated by a **small model** on a GPU batch tier with strict budget. Target 100–1000× smaller than raw.
- **Routing**: error/flagged runs → longer raw retention; compliance-tagged tenants → archive copy.

### 4.5 Storage tiers

:::visual{id="retention-funnel" caption="Raw 1 EB/day → after dedup/compression → hot 7 days → distilled warm 1 year → cold compliance. See stored EB and $ per tier per phase."}
:::

| Tier | Content | Retention (default) | Format | Storage class |
|---|---|---|---|---|
| Hot | Raw spans + payload segments | 3–7 days (errors 30 d) | Parquet/Lance + packed segments in Iceberg | Standard object storage (EC across AZs) |
| Warm | Distilled runs, rollups, sampled raw | 90 days–1 year | Iceberg gold tables | Infrequent-access class |
| Cold | Compliance copies (tenants who pay) | per contract (years) | Large compressed segments | Archive class |
| Index | Run catalog, vector index of summaries | matches warm | KV/SQL + ANN (hot) + object-storage vectors (warm) | Mixed |

At Phase C, with ~10× dedup+compression and 7-day hot retention, hot ≈ 0.1 EB/day × 7 ≈ **0.7 EB** (not 365 EB). Warm distilled at 1000× reduction ≈ 1 PB/day → 365 PB/year. Feasible, if still large.

### 4.6 Metadata (the true bottleneck)
- **Run catalog**: billions of rows/day → shard by (tenant, run_id hash), time-bucketed tables, TTL. Use distributed SQL/KV (Spanner/DynamoDB/Cassandra/Scylla class) 🟢/🟡, accessed via an AXP **data abstraction layer** (Netflix DAL pattern) so backends can change.
- **Table metadata**: Iceberg catalogs **per tenant bucket and region** (never one global catalog). Streaming commits batched (e.g. every 1–5 min per partition). Dedicated **maintenance service** for manifest rewrites, snapshot expiry and orphan cleanup (Netflix deletes about as much as it ingests).
- **Object counts**: target ≥ 256 MB segment files. Never one object per span or payload.

### 4.7 Query & serving
- **Replay one run**: run catalog → list of (segment file, offset ranges) → parallel ranged GETs → reassemble. Hot tier p95 < 2 s; warm runs replay from distilled + sampled raw.
- **Fleet analytics**: Pinot/ClickHouse over rollups (sub-second); Trino/Spark over Iceberg gold for ad-hoc.
- **Semantic search**: ANN over run-summary embeddings (hot: HNSW for recent 7–30 days per tenant; warm: object-storage vectors such as S3 Vectors-class), hybrid with structured filters from the catalog.
- **Agent-facing API**: agents themselves query their past runs ("what did we do last time for this customer?") through a permission-scoped memory/retrieval API. This is the bridge to AI 03 memory.

### 4.8 Governance at exabyte scale
- **Tenant isolation**: separate prefixes/buckets per tenant bucket-group, per-tenant KMS keys, row-level filters in query engines.
- **Residency**: regional lakes. Raw data never leaves its region; only anonymized aggregates may.
- **Right to erasure at EB scale via crypto-shredding**: encrypt payload segments with per-(tenant, user or data-subject, period) data keys held in the policy & key service. Erasure = delete the key, which makes the bytes unreadable without rewriting exabytes. Background compaction physically removes them later.

:::visual{id="crypto-shredding" caption="Payloads encrypted with per-subject keys; delete one key; show which segments become unreadable immediately and when compaction reclaims space."}
:::

- **Legal hold** overrides TTL (policy service consulted by compaction/expiry jobs; strongly consistent, Concepts 02).
- **Training-data use** gated by tenant consent flags and licensing metadata. Curated exports get MinHash near-dedup + PII scrub + provenance Merkle roots (Concepts 10, 14).

### 4.9 Multi-region
- **Regional autonomy**: each region runs the full stack (cells inside). No synchronous cross-region path on ingest.
- **What replicates cross-region**: run catalog *summaries* (for global search, if residency allows), policy/key metadata (strongly consistent), gold rollups. **Not** raw exhaust.
- **Region loss**: hot raw in that region is unavailable (durable via EC across AZs; lost only in a multi-AZ disaster). Agents keep running and buffer locally, or collectors fail over to a neighbour region **only if residency allows**. Analytics degrade gracefully.
- **Static stability**: pre-provisioned collector and log capacity at N+1 AZ; no control-plane calls needed to keep ingest running (Concepts 16).

### 4.10 Cost model per phase (order of magnitude; validate with current pricing)

| Line item | Phase A | Phase C (with design levers) | Main levers |
|---|---|---|---|
| Ingest compute | low | large | batching, zstd dictionaries, stateless brokers |
| Network | small | dominant if careless | AZ-local writes; object-storage-native log |
| Hot storage | ~0.03–0.1 EB-months | ~0.7 EB | short TTL, dedup, compression |
| Warm storage | small | ~0.4 EB/yr | distillation ratio |
| GPU distillation | none | significant | small models, only for finished runs, batch tier, skip routine runs |
| Metadata stores | small | large | segment sizing, TTL, sharding |
| Query compute | small | medium | rollups, sketches, pruning |

## 5. Build vs buy per layer

| Layer | Phase A | Phase B | Phase C |
|---|---|---|---|
| SDK & collectors | 🔴 (your product) | 🔴 | 🔴 |
| Ingest log | 🟢 managed Kafka/Kinesis | 🟡 object-storage-native (vendor) | 🔴/🟡 own log with sharded metadata, or deep vendor partnership |
| Stream processing | 🟡 managed Flink | 🟡 | 🟡/🔴 custom operators, state tuning |
| Object storage | 🟢 | 🟢 | 🟢 cloud, or 🔴 own hardware for archive if economics prove it |
| Table format + catalog | 🟢 Iceberg + managed catalog | 🟡 per-tenant catalogs | 🔴 custom maintenance + catalog sharding |
| Run catalog | 🟢 DynamoDB/Spanner/Cosmos | 🟡 via DAL | 🟡 via DAL, multi-backend |
| Real-time OLAP | 🟢 ClickHouse Cloud/Pinot | 🟡 | 🟡 |
| Vector index | 🟢 managed | 🟡 tiered (hot ANN + object-storage vectors) | 🔴 tiering logic |
| Policy & keys | 🟡 KMS + your service | 🔴 crypto-shredding service | 🔴 |

## 6. The data generator (auxiliary system for testing at scale)

You can't validate an exabyte design without exabyte-like traffic. AXP ships with **AXP-Gen**, a synthetic agent-exhaust generator.

:::visual{id="agent-traffic-generator" caption="In-browser mini version: choose agent archetypes, tenants (Zipf), runs/s, failure rates; watch the pipeline's queue depths, dedup ratio, file sizes and cost meter in real time."}
:::

AXP-Gen spec:
- **Archetypes**: support agent (short runs, many tools), coding agent (long contexts, big tool outputs), research agent (many retrievals, sub-agents), browser agent (screenshots), batch/ETL agent (huge outputs).
- **Distributions**: tenants Zipf(s≈1.1); spans/run lognormal; payload sizes lognormal with heavy tail; shared-prefix probability per archetype (controls dedup); error/retry rates; diurnal + launch-spike patterns; replay of anonymized real traces when available.
- **Determinism**: seeded; same seed = same byte stream (reproducible benchmarks).
- **Scale-out**: stateless generator pods; each emits through the real SDK so the SDK is load-tested too. Target 10–100 GB/s per 100 pods. Use them for "game days" at a fraction of Phase B, then extrapolate with measured per-component scaling curves.
- **Chaos hooks**: inject AZ loss, slow object storage, metadata throttling, hot tenant bursts, poison payloads, clock skew.
- **Outputs**: per-layer throughput/latency curves, cost per TB ingested, small-file counts, catalog commit latency, dedup ratio. These feed the cost calculator.

## 7. Phased roadmap

1. **Phase A (0–6 months, 1 PB/day):** SDK + collectors; managed Kafka + Flink + S3 + Iceberg + ClickHouse + DynamoDB/Spanner run catalog; replay & dashboards; retention policies; AXP-Gen v1.
2. **Phase B (6–18 months, 100 PB/day):** object-storage-native log; per-tenant catalogs + maintenance service; distillation tier; tiered vector index; cells per region; crypto-shredding.
3. **Phase C (18–36 months, 1 EB/day):** sharded log metadata (own or partner); aggressive distillation and sampling defaults; cold-tier economics review (own hardware?); multi-backend DAL; formal cost SLOs per tenant.

## 8. Failure modes

Small-file explosion from streaming commits; catalog hot partition for a giant tenant; deletion/compaction backlog breaking retention promises (legal risk); GPU distillation backlog → warm tier gaps; PII in payloads from a tenant who disabled redaction; SDK buffering causing agent memory pressure; cross-AZ traffic creeping back via a "temporary" replicated topic; cost per tenant exceeding the 5% target with no alerting.

## 9. Interview angle

- **IC:** envelope math and data model; why content addressing.
- **EM:** phased delivery, team topology (ingest, storage, query, governance, SDK), on-call.
- **Director:** cost model and pricing (who pays for retention?), build vs buy per phase, risk register (privacy, residency, provider concentration).
- **Architect:** metadata design, tiering, crypto-shredding, multi-region autonomy, and the "what to keep" policy as the core architectural decision.

## Check yourself

:::quiz
```yaml
- q: "At 1 EB/day, why write ingest batches directly to object storage instead of a classic replicated broker?"
  options: ["Lower latency", "Avoid cross-AZ replication traffic, which would cost on the order of millions of dollars per day", "Simpler schemas", "Better compression"]
  answer: 1
  why: "Object storage provides multi-AZ durability internally; broker-to-broker replication pays transfer on every byte."
- q: "What makes right-to-erasure feasible over exabytes of immutable files?"
  options: ["Rewrite all files nightly", "Crypto-shredding: delete per-subject encryption keys", "Delete whole buckets", "Ignore it"]
  answer: 1
  why: "Deleting the key makes data unreadable immediately; compaction reclaims space later."
- q: "IDC estimates ~274 ZB generated in 2026 but only ~13 ZB installed storage. The design implication?"
  options: ["Buy more disks", "Decide what to keep: distill, sample, and expire aggressively", "Store only metadata", "Use tape"]
  answer: 1
  why: "Retention policy is the core architecture decision in the agent era."
```
:::

## Sources

See frontmatter. All $ figures are list-price orders of magnitude for reasoning; recompute with the calculator using current pricing and negotiated rates.
