---
title: Problem bank — 40+ design problems with rung-by-rung solutions
slug: problem-bank
track: system-design
order: 14
level: principal
minutes: 30
summary: The practice catalogue. Each problem has a prompt, clarifying questions, estimates, a solution at 3 scales, deep dives, and IC/EM/Director/Architect follow-ups. Seeds data/problems.yaml and /practice pages.
tags: [practice, interview]
updated: 2026-12-11
---

## Problem template (each `/practice/[slug]` page)

```yaml
slug: url-shortener
title: Design a URL shortener
domains: [kv, caching, id-generation]
levels: [IC, EM, Architect]
prompt: "..."
clarify: ["Custom aliases?", "Analytics?", "Expiry?", "Read:write ratio?"]
estimates: { users: 1e8, writes_per_day: 1e8, reads_per_day: 1e10, record_bytes: 500, years: 5 }
rungs:
  - scale: "1M URLs/day"
    design: "..."
  - scale: "100M/day"
    design: "..."
  - scale: "Global, 10B reads/day"
    design: "..."
deep_dives: ["id generation without collisions", "hot links", "analytics pipeline"]
followups:
  IC: [...]
  EM: [...]
  Director: [...]
  Architect: [...]
rubric: [requirements, estimation, high_level, deep_dive, tradeoffs, communication, leadership]
```

## Catalogue

### A. Classic foundations
1. URL shortener (ids, KV, cache, analytics stream)
2. Rate limiter as a service (token bucket, Redis Lua, global vs local)
3. Distributed unique ID generator (Snowflake, UUIDv7, clock skew)
4. Key-value store (Dynamo-style: ring, quorum, hinted handoff, anti-entropy)
5. Distributed cache (sharding, replication, hot keys, eviction)
6. Notification system (fan-out, provider limits, priorities, dedupe, preferences)
7. Web crawler (frontier, politeness, dedup with bloom filters, 10B pages)
8. Distributed job scheduler / cron (leases, exactly-once triggers, Temporal-style)

### B. Social & content
9. News feed (fan-out on write vs read, celebrities, ranking pipeline)
10. Chat / messaging (Discord/WhatsApp: connections, ordering per channel, trillions of messages, E2E)
11. Comments & likes at viral scale (counters, write sharding, CRDT counters)
12. Video platform (upload → transcode DAG → CDN, view counting, recommendations)
13. Photo storage (Haystack-style blob store, EB scale, erasure coding)
14. Typeahead / search autocomplete (tries, top-k, streaming updates)
15. Collaborative editor (Google Docs/Figma: OT vs CRDT, presence, multiplayer server)

### C. Marketplaces & real-time
16. Ride-hailing (Uber: geo-index H3/S2, driver location 1M updates/s, matching, surge, trip state machine)
17. Food delivery (Swiggy/DoorDash: order lifecycle, dispatch, ETA ML)
18. Hotel/flight booking (inventory, overbooking, holds with TTL, double-booking prevention)
19. Ticketing flash sale (1M users for 10K seats: queueing room, reservations, fairness)
20. E-commerce checkout (cart, inventory reservation, payments saga, idempotency)
21. Proximity / Yelp (geohash, quadtree, read-heavy)
22. Leaderboard (sorted sets, sharded top-k, global vs regional)

### D. Fintech & correctness
23. Payment system (ledger double-entry, idempotency, reconciliation, PSP failures)
24. Wallet & balances multi-region (home region, escrow, no double-spend)
25. Stock exchange / order matching (single-threaded matching engine, LMAX disruptor, µs latency)
26. Fraud detection pipeline (streaming features, model serving < 50 ms)
27. Ad click aggregation (exactly-once counting, 1M clicks/s, late events, reconciliation with batch)

### E. Data platforms (petabyte focus)
28. Logging/metrics platform (10 PB/day ingest, cardinality, tiered storage)
29. Clickstream analytics (Kafka → Flink → Iceberg → Pinot, < 1 min freshness)
30. CDC platform for 500 databases (Debezium fleet, schema evolution, ordering)
31. Data lake for 1 EB (layout, compaction, retention, GDPR deletes, cost)
32. Real-time feature store (online/offline consistency, point-in-time correctness)
33. Distributed file/object storage (S3-like: metadata service, erasure coding, consistency)
34. Time-series DB for IoT (100M devices, downsampling, high cardinality)
35. Search engine for a marketplace (indexing pipeline, relevance, 50K QPS)

### F. Multi-tenant SaaS & platform
36. Multi-tenant SaaS (Notion/Slack: tenancy models, noisy neighbours, data residency, cells)
37. Feature flag / config service (global push in seconds, consistency, safety)
38. API gateway (auth, quotas, routing, 1M RPS)
39. CI/CD platform (build caching, artifact storage, fair scheduling)
40. Global DNS / CDN (anycast, cache hierarchy, purge)
41. Webhook delivery platform (retries, ordering, per-endpoint isolation)
42. Multi-region active-active user profile service (the interview that started this site)

### G. Frontier scale
43. Agent-era exhaust platform: 1 PB/day → 1 EB/day (full worked design in SD 19)
44. Global LLM inference platform for 100M users (cache-aware routing, KV-memory admission, multi-provider fallback — see AI 06)
45. Exabyte data-lake migration to cloud with zero user disruption (Uber-style path translation + ownership mapping — see SD 18)

## Worked example — #42 Multi-region active-active profile service

**Prompt:** 500M users worldwide, profile reads p99 < 50 ms anywhere, writes p99 < 200 ms, survive a full region loss, EU data stays in EU.

**Clarify:** Which fields need global uniqueness (username)? Who reads profiles (self vs others)? Consistency for self-edits? RPO target?

**Estimates:** 500M users × 2 KB = 1 TB (×3 replicas ×regions). Reads 200K/s peak, writes 5K/s.

**Design:**
- **Home region per user** (set at signup by residency; EU users pinned to EU regions). Writes route to home (GeoDNS → any edge → forwarded).
- **Store:** geo-partitioned distributed SQL (CockroachDB `REGIONAL BY ROW` / Spanner) *or* regional Postgres clusters + async replication of a read model to other regions via CDC → Kafka → regional KV (DynamoDB/Scylla) for global reads.
- **Username uniqueness:** a global consensus table (Spanner/Cockroach `GLOBAL`/DSQL) — one cross-region RTT on signup only.
- **Read path:** local cache → local read model (stale ≤ seconds) → self-reads served from home region (read-your-writes) or by version token.
- **Failover:** each home region has sync standby in a second AZ (RPO 0 for AZ loss); cross-region async (RPO seconds) or consensus (RPO 0) depending on tier; statically stable spare capacity.
- **Compliance:** EU rows never replicate outside EU; global read model carries only non-PII public fields.

**Follow-ups:**
- *IC:* How do you handle a user editing from Tokyo whose home is Frankfurt?
- *EM:* Migration from single-region with zero downtime: phases, dark reads, rollback.
- *Director:* Cost of 3 regions vs SLA revenue; build vs buy distributed SQL.
- *Architect:* What breaks if clocks skew 500 ms? Conflict model if you allowed multi-writer for "status" field?
