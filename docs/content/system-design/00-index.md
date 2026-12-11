---
title: System Design — from 1K users to exabytes
slug: index
track: system-design
order: 0
level: foundation
minutes: 5
summary: How this track is organized and how to study it for EM / Director / Principal / Architect interviews.
tags: [index]
updated: 2026-12-11
---

# System Design at every scale

The core lesson of this track: **architecture is a function of scale, and each order of magnitude breaks something different.** At 10K users the risk is building too much. At 10M the risk is a single database. At 1B it's one region, one deploy or one bad config taking down everyone. At petabytes, *moving* data becomes the expensive part and computing on it is secondary.

## Modules

| # | Module | You'll be able to… |
|---|---|---|
| 01 | Foundations | Estimate QPS/storage in 2 minutes; reason about latency, CAP/PACELC, consistency models |
| 02 | **Scale Ladder** | Draw the right architecture for any rung from 1K users to 1B users / 10 GB to 1 EB |
| 03 | Storage engines & DB internals | Explain B-tree vs LSM, WAL, MVCC, indexes, isolation levels |
| 04 | Database landscape | Choose among ~60 databases and defend the choice |
| 05 | Partitioning & sharding | Pick shard keys, handle hot keys, global data, cross-shard queries, online resharding |
| 06 | Replication, consistency & multi-region | Design active-passive / active-active, quantify RPO/RTO, resolve conflicts |
| 07 | Caching | Layer caches, handle invalidation, stampedes, hot keys |
| 08 | Streaming & event pipelines | Kafka internals, exactly-once, CDC, outbox, stream processing at trillions/day |
| 09 | Lakehouse & petabyte analytics | Iceberg/Delta/Hudi, compaction, query engines, cost at PB–EB |
| 10 | Scaling Postgres/MySQL/RDS | Take a relational DB from 1 box to hundreds of shards, the way OpenAI, Figma and Notion did |
| 11 | Application-layer scaling | Stateless services, cells, backpressure, rate limiting, service mesh |
| 12 | Reliability, observability & cost | SLOs, error budgets, incident patterns, FinOps |
| 13 | Case studies | Uber, Netflix, Discord, Figma, Notion, OpenAI, Meta, Amazon, LinkedIn, Shopify, Stripe |
| 14 | Problem bank | 40+ problems with rung-by-rung solutions |
| 15 | Leadership interview playbook | How EM / Director / Architect rounds are scored and how to narrate |
| 16 | Cloud & OSS reference map | AWS / GCP / Azure / OSS equivalents for every building block |
| 17 | **Where the cloud stops** | Know exactly what managed services guarantee across AZs/regions, why cloud multi-region is hard, and when to build |
| 18 | **Hyperscaler internals** | Explain how Google, Meta, Microsoft, Amazon, Netflix, LinkedIn and Uber run exabytes |
| 19 | **Capstone: agent-era data platform** | Design 1 PB/day → 1 EB/day ingest, storage, governance and serving for AI agent exhaust |

The **Concepts** track (`/learn/concepts`) explains the mechanisms used throughout: consistent hashing, consensus, quorums, clocks, transactions, leases, gossip, CRDTs, erasure coding, sketches, idempotency, load balancing, admission control, Merkle trees, metadata and cells.

## Study plan (6 weeks, ~1 h/day)

- **Week 1:** 01, 02. Do the envelope calculator for 10 products you use.
- **Week 2:** 03, 04, 05.
- **Week 3:** 06, 07, 08.
- **Week 4:** 09, 10, 11, 12.
- **Week 5:** 13 + 10 problems from 14 (timed).
- **Week 6:** 15 + 10 more problems, each narrated aloud at EM and Architect depth.
- **Weeks 7–8:** Concepts 01–16 (two per day), then SD 17, 18, and the 19 capstone (do it as a written design doc, then compare).
