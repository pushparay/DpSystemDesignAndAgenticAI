---
title: Admission control, backpressure, rate limiting & load shedding
slug: admission-control
track: concepts
order: 13
level: advanced
minutes: 45
summary: How systems stay up when demand exceeds capacity. Token buckets, concurrency limits, adaptive limits (AIMD/Gradient), queue-time shedding, priority, retry budgets, and token-based limits for LLM workloads.
visuals: [backpressure, admission-control, retry-storm]
tags: [rate-limiting, load-shedding, backpressure, retries, quotas]
sources:
  - { title: "Using load shedding to avoid overload (Amazon Builders' Library)", url: "https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/", year: 2019 }
  - { title: "Handling Overload (Google SRE Book)", url: "https://sre.google/sre-book/handling-overload/", year: 2017 }
  - { title: "Performance Under Load — adaptive concurrency limits (Netflix)", url: "https://netflixtechblog.medium.com/performance-under-load-3e6fa9a60581", year: 2018 }
  - { title: "Scaling PostgreSQL to power 800 million ChatGPT users", url: "https://openai.com/index/scaling-postgresql/", year: 2026 }
updated: 2026-12-11
---

## Why you're reading this

At 110% of capacity, a system without admission control doesn't run at 100% and reject 10%. Queues grow, latency rises past client timeouts, clients retry, load becomes 200%, and goodput falls to almost zero: **congestion collapse**. OpenAI described exactly this: retries amplified load against its Postgres primary into a vicious cycle. The cure is to say "no" early, cheaply and fairly.

## Where it shows up

API gateways and WAFs, every cloud API (throttling/429s), database connection poolers, Kafka quotas, Kubernetes API Priority & Fairness, service meshes, job schedulers, LLM provider rate limits (requests and tokens per minute), GPU inference queues, and agent runtimes with step/token budgets.

## Who does it for you

| Where | Status | Behind the scenes |
|---|---|---|
| API Gateway / Apigee / APIM usage plans, WAF rate rules | 🟡 | Token buckets per key/IP |
| Cloud service quotas & throttling (DynamoDB, S3 prefixes, LLM APIs) | 🟢 for them, ⚠️ for you | Provider protects itself and returns 429/ThrottlingException; **your** retries decide whether you recover or melt |
| Envoy local/global rate limit, adaptive concurrency filter | 🟡 | Token bucket; gradient-based concurrency |
| Kafka quotas, Kubernetes API Priority & Fairness | 🟡 | Per-client byte/request quotas; fair queuing |
| Your services' internal admission, priority, budgets | 🟠/🔴 | All yours |

## How it works

:::visual{id="admission-control" caption="Ramp load past capacity: no control vs fixed rate limit vs concurrency limit vs adaptive (gradient) vs queue-time shedding."}
:::

- **Rate limits** (token bucket/leaky bucket/sliding window): cap requests per key per time. Good for fairness and abuse, but blind to *current* capacity.
- **Concurrency limits** (Little's law: concurrency = throughput × latency): cap in-flight work. Adaptive versions (AIMD, Vegas/Gradient as in Netflix's concurrency-limits) find the limit automatically from latency.
- **Queue-time shedding**: drop requests that waited longer than the client's remaining timeout (they're already wasted work). Use LIFO under overload for interactive traffic (CoDel-style).
- **Priority & criticality**: tag requests (CRITICAL / DEFAULT / BATCH / SHEDDABLE); shed from the bottom (Google SRE practice). Health checks and control-plane traffic get reserved capacity.
- **Backpressure**: propagate "slow down" upstream: bounded queues, pull-based consumers, TCP-like flow control, Kafka consumer lag driving producer throttling.
- **Retry budgets**: retries ≤ ~10% of requests per client; exponential backoff with full jitter; retry at one layer only; circuit breakers stop calling a failing dependency.
- **Deadline propagation**: pass remaining time budget downstream (gRPC deadlines) so servers skip doomed work.

:::visual{id="retry-storm" caption="A dependency slows; 3 layers each retry 3× → 27× amplification. Add budgets, jitter and breakers."}
:::

## When you must build it yourself

Every service at 10M+ users needs internal admission control. Provider throttles protect *them*, and gateway rate limits are per-key, not capacity-aware. Multi-tenant SaaS needs per-tenant fairness (weighted fair queuing, shuffle sharding). Data platforms need per-team query concurrency limits and slot reservations.

## Where the cloud falls short

Cloud throttling responses push the problem back to you, and naive SDK retry defaults can amplify outages. Autoscaling reacts in minutes while overload builds in seconds, so admission control is what keeps you alive until capacity arrives. Global, cross-region rate limits are not offered as one consistent primitive; you build them approximately (local buckets with periodic sync).

## How the giants did it

Google: per-request criticality, client-side adaptive throttling (clients reject locally when backend accept ratio drops). Amazon: load shedding by prioritizing cheap rejection, fairness via shuffle sharding. Netflix: adaptive concurrency limits library. OpenAI: rate limiting at app/pooler/proxy/query layers, plus workload isolation for Postgres.

## AI & agentic angle

- **Token-based limits**: LLM providers limit requests/min **and tokens/min**; your gateway must budget both per tenant, and estimate tokens before sending (prompt length + max_tokens).
- **Agent loops** are retry amplifiers: an agent that retries a failing tool 5 times per step, across 20 parallel sub-agents, is a self-made DDoS. Enforce per-run step, token and $ budgets, and per-tool circuit breakers.
- **GPU admission**: admit by KV-cache memory availability, not request count; queue with priority (interactive > batch). Shed or downgrade (smaller model) under pressure.
- **Embedding backfills** must run at lowest priority with their own quota so they don't starve live RAG traffic.

## Failure modes

Rate limit set above real capacity; shedding health checks; retries at every layer; timeouts longer upstream than downstream (inverted); unbounded queues in async workers hiding overload until OOM.

## Interview angle

"What happens at 3× expected traffic?" Walk through: edge rate limits → admission control → priority shedding → degraded features → autoscale → recover, with retry budgets throughout.

## Check yourself

:::quiz
```yaml
- q: "Which is capacity-aware: a per-key token bucket or an adaptive concurrency limit?"
  options: ["Token bucket", "Adaptive concurrency limit", "Both", "Neither"]
  answer: 1
  why: "Concurrency limits adapt to observed latency; token buckets only cap request rate."
```
:::

## Connections

Used in: SD 11, SD 12, Concepts 16; AI 03, AI 04; Problem bank #2, #19, #38.

## Sources

See frontmatter.
