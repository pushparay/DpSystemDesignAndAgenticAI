---
title: Application-layer scaling — stateless services, cells, backpressure and rate limits
slug: app-layer
track: system-design
order: 11
level: intermediate
minutes: 60
summary: Load balancing, statelessness, autoscaling, service boundaries, sync vs async, timeouts/retries/circuit breakers, rate limiting, cell-based architecture, tail latency and hedging, API gateways and service mesh.
prerequisites: [foundations]
visuals: [backpressure, cell-architecture, tail-latency]
tags: [load-balancing, autoscaling, microservices, cells, rate-limiting, resilience]
sources:
  - { title: "The Tail at Scale (Dean & Barroso, CACM)", url: "https://research.google/pubs/the-tail-at-scale/", year: 2013 }
  - { title: "AWS Well-Architected: Reducing scope of impact with cell-based architecture", url: "https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/reducing-scope-of-impact-with-cell-based-architecture.html", year: 2023 }
  - { title: "Timeouts, retries and backoff with jitter (Amazon Builders' Library)", url: "https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/", year: 2019 }
updated: 2026-12-11
---

## Learning goals
- Make any service horizontally scalable and safe to autoscale.
- Design resilient call graphs (timeouts, retries with budgets, circuit breakers, bulkheads).
- Implement rate limiting (token bucket, sliding window) locally and globally.
- Limit blast radius with cells and shuffle sharding.

## Mechanics
### Load balancing
L4 (NLB, connection-level) vs L7 (ALB/Envoy, request-level, routing by path/header). Algorithms: round robin, least-outstanding-requests (best default), consistent hashing (session/cache affinity), **power of two choices**. Global: GeoDNS, anycast, latency-based routing.

### Statelessness
Move state to: DB, cache, object storage, or the client (signed tokens). Sticky sessions only for websockets/real-time, with **connection draining** on deploy. WebSocket scale: a gateway tier holds connections, a pub/sub fabric (Redis/NATS/Kafka) routes messages to the right gateway.

### Sync vs async
Synchronous chains multiply failure probability and add latency. Convert to async (events, queues) anything the user doesn't need in the response. Use **sagas** for multi-service workflows (orchestrated with Temporal/Step Functions or choreographed via events).

### Resilience toolkit
- **Timeouts** on every call (derive from downstream p99.9 + budget).
- **Retries:** only idempotent operations, exponential backoff + **jitter**, **retry budgets** (≤10% extra load), never retry at every layer.
- **Circuit breakers**, **bulkheads** (separate pools per dependency), **load shedding** (reject early with 429/503 when queue time > budget), **graceful degradation** (serve cached/partial).
- **Idempotency keys** on all mutating APIs (store key → result for 24 h).

:::visual{id="backpressure" caption="Bounded queues and early rejection keep latency flat instead of collapsing."}
:::

### Rate limiting
Token bucket (bursty allowed), leaky bucket (smooth), fixed/sliding window counters. Distributed: Redis + Lua atomic scripts, or local token buckets with periodic global sync (cheaper, approximate). Limit per API key, per user, per IP, per endpoint cost.

### Tail latency

:::visual{id="tail-latency" caption="Fan out to 100 backends; the request is as slow as the slowest. Toggle hedged requests."}
:::

If one backend's p99 = 10 ms and you fan out to 100, ~63% of requests hit at least one p99 event. Fixes: hedged/backup requests after p95, tied requests, reduce fan-out, partial results.

### Cells & shuffle sharding

:::visual{id="cell-architecture" caption="Deploy a bad version to cell 3; only its users are affected."}
:::

A **cell** is a complete, independent copy of the stack (services + data partition) serving a subset of customers. A thin **cell router** maps customer → cell. Benefits: blast radius = 1/N, predictable scaling unit, staged deploys cell by cell. **Shuffle sharding** assigns each customer a random subset of nodes so one bad customer can't take out others.

### Platform pieces
API gateway (auth, quotas, routing), service mesh (mTLS, retries, telemetry — Istio/Linkerd/Cilium), service discovery, config/feature flags with gradual rollout, autoscaling on the right metric (concurrency or queue depth, not just CPU), Kubernetes HPA/KEDA/Karpenter.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "100K", do: "2+ instances behind LB, health checks, rolling deploys" }
- { rung: "1M", do: "Timeouts/retries/idempotency, async jobs, autoscaling, rate limits" }
- { rung: "10M", do: "Service split along team lines, gateway, mesh optional, feature flags, sagas" }
- { rung: "100M", do: "Cells, load shedding, retry budgets, progressive delivery" }
- { rung: "1B", do: "Cells per region, shuffle sharding, edge compute, automated capacity management" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Modular monolith | ≤ ~50 engineers, fast iteration | Teams blocked by shared deploys |
| Microservices | Independent team ownership at scale | Unclear domain boundaries |
| Cells | Large multi-tenant SaaS, strict SLAs | Small systems (overhead) |
| Service mesh | Many services, zero-trust networking | < 20 services |
:::

## Failure modes
Retry storms; synchronized cache expiry; autoscaling on CPU while bottleneck is DB connections; deploys that drain all connections at once; cascading timeouts with no budget.

## Interview angle
- **EM/Director:** Conway's law — service boundaries follow team boundaries; cells as an org scaling unit.
- **Architect:** latency/error budgets propagated through the call graph.

## Check yourself
:::quiz
```yaml
- q: "Which retry policy is safest under overload?"
  options: ["Immediate retries x5 at every layer", "Exponential backoff with jitter and a retry budget at one layer", "No timeouts", "Retry non-idempotent writes"]
  answer: 1
  why: "Avoids amplification and synchronized retry waves."
```
:::

## Sources
See frontmatter.
