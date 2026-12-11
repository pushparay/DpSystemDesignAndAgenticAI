---
title: Load balancing & request routing — from DNS to per-request scheduling
slug: load-balancing
track: concepts
order: 12
level: intermediate
minutes: 50
summary: GeoDNS, anycast, L4 vs L7, Maglev, power-of-two-choices, least-outstanding, affinity, zone-aware routing, and state-aware schedulers for LLM inference. What cloud LBs do internally and the routing you still own.
visuals: [p2c-vs-random, global-routing, kv-aware-routing]
tags: [load-balancing, anycast, dns, maglev, p2c, routing, inference]
sources:
  - { title: "Maglev: A Fast and Reliable Software Network Load Balancer", url: "https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/", year: 2016 }
  - { title: "The Power of Two Choices in Randomized Load Balancing (Mitzenmacher)", url: "https://www.eecs.harvard.edu/~michaelm/postscripts/mythesis.pdf", year: 1996 }
  - { title: "Intelligent inference scheduling with llm-d (Red Hat)", url: "https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai", year: 2026 }
  - { title: "CacheRoute: Planned Prefix-Affinity Routing for Large-Scale LLM Serving (Meta)", url: "https://arxiv.org/pdf/2608.19677", year: 2026 }
updated: 2026-12-11
---

## Why you're reading this

Round-robin assumes every request costs the same and every server is equally fast. In reality one request is 2 ms and another 2 s, one server is GC-pausing, and one GPU already holds the 10K-token prompt you're about to send again. Good routing is how you get high utilization **and** low tail latency.

## Where it shows up

Every request path: DNS, anycast edges, CDNs, L4/L7 load balancers, API gateways, service meshes, client-side gRPC balancing, database proxies (PgBouncer/Vitess/DBProxy), Kafka consumer assignment, and LLM inference schedulers that pick a GPU replica per request.

## Who does it for you — layers of routing

```mermaid
flowchart LR
  C[Client] --> DNS[GeoDNS / latency-based DNS] --> ANY[Anycast edge POP]
  ANY --> GLB[Global L7 LB / CDN] --> RLB[Regional L4 LB] --> L7[L7 proxy / gateway / mesh]
  L7 --> SVC[Service instances]
  L7 --> SCHED[State-aware scheduler e.g. LLM endpoint picker] --> GPU[GPU replicas]
```

| Layer | Cloud offering | Behind the scenes | You own |
|---|---|---|---|
| DNS | Route 53 (latency, geo, weighted, failover), Cloud DNS, Azure Traffic Manager | Anycast DNS resolvers, health checks | TTLs, failover policy, record design |
| Anycast + global LB | GCP global LB (single anycast IP), AWS Global Accelerator, CloudFront, Azure Front Door | BGP anycast to nearest POP; Maglev-style consistent hashing | Which regions are eligible, failover weights |
| L4 | NLB, GCP Network LB, Azure LB | Flow hashing, connection tracking | Cross-zone settings, preserving client IP |
| L7 | ALB, GCP HTTP(S) LB, App Gateway, Envoy/NGINX | Least outstanding requests, weighted target groups | Algorithm, timeouts, retries, outlier detection |
| Service mesh / client-side LB | Istio/Linkerd/gRPC xDS, App Mesh (retired) | Per-request P2C/least-request, zone-aware | Configuration, subsetting |
| Stateful/AI scheduling | llm-d / Gateway API Inference Extension, NVIDIA Dynamo router, vLLM router | KV-cache index, queue depth, LoRA adapter residency | 🔴/🟡 mostly yours today |

## How it works — algorithms

:::visual{id="p2c-vs-random" caption="1,000 servers, heterogeneous requests: random vs round-robin vs power-of-two-choices vs least-outstanding. Watch max queue length."}
:::

- **Round-robin / random**: fine for uniform, short requests.
- **Least connections / least outstanding requests (LOR)**: adapts to slow servers; needs global view (works within one LB).
- **Power of two choices (P2C)**: pick 2 random servers, send to the less loaded. Max load drops from ~log N/log log N to ~log log N. Works with **stale, local** information, so it's ideal for many independent client-side balancers.
- **Consistent hashing / Maglev / rendezvous** for affinity (see 01); **bounded load** to avoid hot servers.
- **Weighted** for canaries and heterogeneous hardware.
- **Zone-aware / locality-first**: stay in AZ to cut latency and cross-AZ data charges; spill over when unhealthy or overloaded.
- **Subsetting**: each client connects to a subset of backends (Google's deterministic subsetting) to cap connection counts at large fleet sizes.

### Global routing & failover

:::visual{id="global-routing" caption="Users worldwide; fail a region; compare DNS failover (TTL-bound) vs anycast global LB (seconds)."}
:::

- DNS failover is limited by **TTL and resolver caching** (clients may keep stale answers for minutes).
- Anycast global LBs shift traffic in seconds but are themselves global control planes, so understand their failure modes.
- **Home-region routing**: the edge decodes tenant/user → home region (a signed cookie or token claim) and forwards there (see SD 06).

## When you must build it yourself

- **State-aware routing**: sessions, actors, shard owners, **LLM KV caches, LoRA adapters, GPU memory pressure**.
- **Tenant-aware routing**: cell routers (see 16), noisy-neighbour isolation.
- **Cost-aware routing**: keep traffic in-AZ and in-region to avoid data transfer charges, which matter at PB scale.

## Where the cloud falls short

Cloud LBs balance **connections or requests**, not **work**. They don't know a request's cost (prompt length, query complexity) or server state (cache contents, queue of decode tokens). For LLM serving, cache-blind balancing wastes GPU time. Recent research and production routers report large TTFT and throughput gains from prefix-affinity scheduling (Meta's CacheRoute raised KV hit rate from ~64% to ~93% on a 60-GPU setup).

## How the giants did it

Google Maglev (software L4 on commodity servers, consistent hashing, ECMP), Google deterministic subsetting, Meta Katran (eBPF/XDP L4 LB, open source), Netflix Zuul + Eureka client-side LB, Envoy (born at Lyft) with outlier detection and zone-aware routing, Cloudflare Unimog.

## AI & agentic angle

- **LLM inference**: route by (prefix cache overlap, queue depth, KV memory free, adapter loaded); separate prefill and decode pools (disaggregated serving) with their own schedulers.
- **Model gateway**: route by task difficulty (small → large model cascade), price, provider health, tenant quota (see AI 04).
- **Agent runtimes**: route each step to the worker holding the session sandbox; long-running sessions need drain-aware routing during deploys.

## Failure modes

DNS TTL ignored by clients; cross-zone LB doubling data-transfer cost; retries from LB + client + mesh multiplying load; sticky sessions pinning load to dead or overloaded nodes; anycast routing users to a "near" but degraded POP.

## Interview angle

For any design: name each routing layer, the algorithm, the affinity needs, and what happens when a region/AZ fails.

## Check yourself

:::quiz
```yaml
- q: "Why does power-of-two-choices work well for many independent client-side balancers?"
  options: ["It needs a global queue", "It drastically reduces max load even with stale local info", "It guarantees affinity", "It avoids TLS"]
  answer: 1
  why: "Comparing two random candidates is enough to avoid hot spots."
```
:::

## Connections

Prerequisites: Concepts 01, 07. Used in: SD 11, SD 06, Concepts 16; AI 04.

## Sources

See frontmatter.
