# Roadmap

## Phase 0 — Foundation
- [ ] Scaffold Next.js + TS + Tailwind v4 + velite + Pagefind
- [ ] Design tokens + primitives (03-design-system)
- [ ] MDX directives + VisualPlaceholder + themed Mermaid
- [ ] App shell, routes, nav, search, theme toggle
- [ ] Global Scale Slider context + `:::scale-ladder` renderer
- [ ] Progress tracker (localStorage)

## Phase 1 — System Design core (P0 visuals)
- [ ] Lessons 01–06 rendered
- [ ] Visuals: `scale-morph`, `latency-ladder`, `envelope-calc`, `btree-vs-lsm`, `consistent-hash-ring`, `shard-split`, `quorum-sim`, `raft-election`, `multi-region-topologies`, `cap-pacelc-explorer`
- [ ] Database Atlas page + `data/databases.yaml`

## Phase 2 — Pipelines & data platform
- [ ] Lessons 07–12 rendered
- [ ] Visuals: `cache-stampede`, `kafka-partitions`, `exactly-once`, `cdc-flow`, `lakehouse-layers`, `compaction`, `pg-scaling-path`, `backpressure`, `cell-architecture`, `tail-latency`

## Phase 3 — Practice
- [ ] Lessons 13–16
- [ ] Problem Bank pages + Mock Room + rubric

## Phase 4 — AI Systems
- [ ] AI lessons 01–05
- [ ] Visuals: `rag-pipeline`, `ann-index`, `agent-loop`, `kv-cache`, `continuous-batching`, `context-assembly`

## Phase 4b — Concepts track & cloud boundary
- [ ] Concept pages 01–16 rendered with ResponsibilityBadge strip and Connections panel
- [ ] Concept graph YAML validation + `/map` page + lesson "Concepts behind this" chips
- [ ] `/cloud` responsibility matrix page
- [ ] P0 visuals: `kv-aware-routing`, `fencing-token`, `2pc-vs-saga`, `erasure-coding`, `outage-cascade`, `metadata-scaling`, `clock-skew`, `crdt-merge`
- [ ] P1 visuals: remaining concept visuals (see 04 §Concepts track visuals)

## Phase 4c — Frontier scale
- [ ] SD 17 Where the cloud stops (+ `responsibility-matrix`, `build-vs-buy-curve`)
- [ ] SD 18 Hyperscaler internals (+ `hyperscaler-stack-compare`)
- [ ] SD 19 Capstone (+ `zb-cost-calculator`, `axp-architecture`, `retention-funnel`, `crypto-shredding`, `agent-traffic-generator`)
- [ ] AI 06 Distributed primitives in AI (+ `ai-primitives-map`, `straggler-sim`, `checkpoint-pipeline`, `agent-saga`)
- [ ] Problem bank #43: agent-era exhaust platform (links to SD 19)

## Phase 5 — Nice to have
- [ ] Supabase progress sync
- [ ] Spaced-repetition review page
- [ ] Printable cheatsheets (PDF via print CSS)

## Content freshness watch-list (re-verify quarterly)
- Cloud multi-region guarantees: Aurora Global Database lag/RPO, DynamoDB MREC/MRSC regions & limits, S3 RTC, GCS turbo replication, Aurora DSQL regions.
- Hyperscaler numbers: S3 objects/rps, Colossus filesystem sizes, Meta storage cluster counts, LinkedIn Northguard migration status, Uber GCS migration status, Netflix warehouse size.
- IDC DataSphere/StorageSphere forecasts.
- LLM serving routers (llm-d, Dynamo) capabilities.

## Open questions
- Whiteboard: tldraw (richer, heavier) vs Excalidraw embed (lighter)? Default: Excalidraw.
