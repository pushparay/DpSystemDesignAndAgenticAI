---
title: Caching at every layer
slug: caching
track: system-design
order: 7
level: intermediate
minutes: 55
summary: Client, CDN, edge, app, distributed and DB caches; cache-aside vs read/write-through; invalidation via CDC; stampedes, hot keys and the cache-as-hidden-database trap.
prerequisites: [foundations]
visuals: [cache-stampede]
tags: [cache, redis, cdn, invalidation, stampede]
sources:
  - { title: "Scaling Memcache at Facebook (NSDI)", url: "https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf", year: 2013 }
  - { title: "How Uber serves over 40 million reads per second using an integrated cache", url: "https://www.uber.com/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache/", year: 2024 }
updated: 2026-12-11
---

## Learning goals
- Place caches at the right layer and size them from hit-rate math.
- Choose a write/invalidation strategy and explain its consistency.
- Prevent stampedes, hot-key meltdown and cold-start outages.

## Intuition
A cache trades **freshness for latency and load**. With a 99% hit rate, the database sees 1% of reads. Drop to 90% and it sees 10× more. **A cache's hit rate is effectively capacity you are borrowing, and it can disappear on you.**

## Mechanics

### Layers
Browser/app cache → **CDN/edge** (static, and increasingly API responses with short TTL + `stale-while-revalidate`) → API gateway response cache → **in-process cache** (Caffeine/LRU; µs; per-instance inconsistency) → **distributed cache** (Redis/Valkey/Memcached; ~0.2–1 ms) → DB buffer pool.

### Patterns
| Pattern | Read | Write | Consistency |
|---|---|---|---|
| **Cache-aside** (lazy) | miss → DB → populate | write DB, then **delete** key | Short stale window; race: delete-then-stale-populate (use leases/versions) |
| **Read-through** | cache library loads | — | as above |
| **Write-through** | — | write cache + DB synchronously | Fresher; write latency ↑ |
| **Write-behind** | — | write cache, flush async | Fast; risk of loss |
| **CDC-driven invalidation** | — | DB commit → binlog/WAL → invalidator deletes/updates keys | Ordered, reliable; decoupled from app code (Uber's CacheFront uses change streams from Docstore) |

**Delete, don't update, on write** (avoids out-of-order overwrite). Use **leases** (Facebook memcache) or **version checks** to stop stale sets.

### Stampede / thundering herd

:::visual{id="cache-stampede" caption="A hot key expires; 1,000 requests miss at once. Toggle single-flight, early refresh and stale-while-revalidate."}
:::

Mitigations: request coalescing (single-flight), probabilistic early expiration (XFetch), jittered TTLs, serve-stale-while-revalidate, lease tokens, warm-up before failover.

### Hot keys
Detect (client-side sampling, Redis `--hotkeys`), then: local in-process cache for top-N keys, replicate key across shards (`key#0..#k`), CDN for public data.

### Sizing
Working set × (1 + overhead ~30–50% for Redis objects) / per-node RAM; plan for **one-node-loss hit-rate drop** and cold-start: if the DB can't survive 0% hit rate, cache is part of your availability path and needs replicas, multi-AZ and warm failover.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "1M", do: "Single Redis primary+replica, cache-aside for hot reads, CDN for assets" }
- { rung: "10M", do: "Redis cluster, CDC invalidation, single-flight, in-process L1 for config" }
- { rung: "100M", do: "Cache per cell/region, hot-key replication, cache warmers, capacity plan assumes cache loss" }
- { rung: "1B", do: "Multi-tier (edge KV, regional cache, local L1); cache as a platform service with SLOs; tens of millions reads/s" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Cache-aside + TTL | Default | Strict freshness |
| Write-through | Read-after-write UX critical | Write-heavy keys |
| CDC invalidation | Many writers, many services | Tiny apps (overkill) |
| Edge caching of APIs | Public, cacheable responses | Personalized/authorized data without careful keying |
:::

## Failure modes
Cache flush → DB meltdown; caching errors/empty results without short TTL; per-team ad-hoc caches with inconsistent invalidation (the problem Uber centralized); cross-region failover with cold caches.

## Interview angle
- **IC:** pattern + invalidation + stampede.
- **Architect:** cache's role in availability math; consistency contract per endpoint.
- **Director:** centralize caching as a platform with ownership (as Uber did) instead of N teams running Redis.

## Check yourself
:::quiz
```yaml
- q: "On write, why delete the cache key instead of setting the new value?"
  options: ["Saves memory", "Avoids out-of-order sets leaving stale data", "Redis can't update", "Faster"]
  answer: 1
  why: "Concurrent writers can set values out of order; delete + repopulate from DB is safer."
```
:::

## Sources
See frontmatter.
