---
title: Cells, control planes vs data planes & static stability
slug: cells-static-stability
track: concepts
order: 16
level: principal
minutes: 50
summary: Why big outages are usually control-plane or dependency failures. How to cap blast radius with cells and shuffle sharding, keep data planes running when control planes die, and avoid hidden dependencies on one cloud region (the October 2025 us-east-1 lesson).
visuals: [cell-architecture, outage-cascade]
tags: [cells, blast-radius, control-plane, static-stability, resilience]
sources:
  - { title: "Static stability using Availability Zones (Amazon Builders' Library)", url: "https://aws.amazon.com/builders-library/static-stability-using-availability-zones/", year: 2020 }
  - { title: "Reducing the scope of impact with cell-based architecture (AWS Well-Architected)", url: "https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/reducing-scope-of-impact-with-cell-based-architecture.html", year: 2023 }
  - { title: "Summary of the Amazon DynamoDB service disruption in us-east-1 (AWS)", url: "https://aws.amazon.com/message/101925/", year: 2025 }
  - { title: "AWS outage analysis October 20, 2025 (ThousandEyes)", url: "https://www.thousandeyes.com/blog/aws-outage-analysis-october-20-2025", year: 2025 }
updated: 2026-12-11
---

## Why you're reading this

On 19–20 October 2025, a latent race condition in DynamoDB's automated DNS management left the regional endpoint `dynamodb.us-east-1.amazonaws.com` with an empty record. AWS services that depend on DynamoDB failed in turn: EC2 instance launches and NLB health checks were affected, and impact lasted around 15 hours across many services and customers worldwide. **Your system was "multi-AZ", but its dependencies weren't independent.** This page covers how to design so that one bad config, deploy or dependency hits only a slice of users.

## Where it shows up

AWS's own services (regional cells inside DynamoDB and others), Slack's cellular architecture, Shopify pods, Salesforce instances, multi-tenant SaaS with enterprise SLAs, large Kubernetes fleets split into many clusters, and every **control plane vs data plane** split (Kubernetes API vs kubelets, DNS automation vs resolvers, cloud consoles vs running instances).

## Who does it for you

| Where | Status | Notes |
|---|---|---|
| AWS services internally | 🟢 | DynamoDB has regional "cells" (the DNS automation managed records for them); AWS uses cells widely |
| Multi-AZ managed services | 🟢 | AZ independence for data planes |
| **Your** cell architecture, router, cell placement, deploy waves | 🔴 | No cloud product gives you cells for your app |
| AZ evacuation | 🟡 | Route 53 ARC zonal shift / zonal autoshift; GCP & Azure equivalents |
| Global dependencies (IAM, DNS, STS, control planes homed in one region) | ⚠️ | Understand which global features depend on us-east-1 or equivalent |

## How it works — core ideas

- **Data plane** = serves requests (proxies, storage nodes, app servers). **Control plane** = changes configuration (create/scale/failover/deploy). Control planes are more complex and change more often, so they fail more often. Data planes must keep working **without** them.
- **Static stability**: the system keeps working during an impairment **without making changes**. Pre-provision capacity in each AZ/region (don't count on launching instances during the outage); cache credentials, config and DNS answers; avoid needing the control plane to fail over.
- **Cells**: N independent copies of the full stack, each serving a fixed subset of customers, with a **thin, simple router**. Blast radius = 1/N. Deploy cell by cell.
- **Shuffle sharding**: each customer gets a random small subset of workers. Two customers rarely share the same full subset, so one poison customer can't take down others.
- **Constant work**: systems that do the same work regardless of load or state (e.g. push full config every minute instead of deltas) don't fall over when things change suddenly.

:::visual{id="cell-architecture" caption="Router maps tenants to 8 cells; deploy a bad version to cell 3; only its tenants are affected."}
:::

:::visual{id="outage-cascade" caption="Replay a DNS-dependency failure: dependency → control plane → health checks → retries. Toggle static stability, cached DNS and cells to see what survives."}
:::

### Designing cells

1. **Partition key** = tenant/customer (sometimes region × tenant).
2. **Cell = full stack** (compute + data + queues). No shared databases between cells.
3. **Router**: as dumb as possible. A cached mapping (tenant → cell) replicated everywhere, updated by a separate control plane. The router must keep working with a stale map.
4. **Cell size**: big enough to be efficient, small enough to limit blast radius and to rebuild quickly (e.g. ≤ 5–10% of customers).
5. **Migration**: tenants move between cells online (like shard moves).
6. **Global services** (billing, identity) are minimized, heavily cached and designed for graceful degradation.

## When you must build it yourself

Any SaaS above ~$10M ARR with enterprise SLAs, any platform where one tenant can overload others, and any system that must survive a provider's regional control-plane failure. At 100M+ users, cells are the unit of deploy, capacity planning and incident isolation.

## Where the cloud falls short

- The cloud's own resilience is per service and per region; **cross-service dependencies** (DynamoDB → EC2 launches → NLB health) can cascade inside the provider.
- Several global control-plane functions have historically been homed in us-east-1. Multi-region customers still felt the 2025 outage through those dependencies and through their own reliance on launching capacity during recovery.
- Failover itself is a control-plane action (promote DB, change DNS, scale up). If you need the control plane to fail over, you may not be able to fail over.

## How the giants did it

- **Amazon**: cells across many services, static stability, shuffle sharding (Route 53), constant-work config push.
- **Slack**: cellular architecture after AZ-level incidents, with traffic drained per AZ.
- **Shopify pods**, **Salesforce cells**, **Stripe** and others: tenant-isolated stacks.
- **Netflix**: regional evacuation drills (Chaos Kong) and pre-scaled capacity so a region can absorb another's traffic.

## AI & agentic angle

- **AI platform cells**: model gateway + agent runtime + vector shard + sandboxes per cell, so a runaway agent loop or poisoned index stays inside one cell.
- **Provider dependency**: an LLM provider outage is a control-plane-like global dependency. Use multi-provider fallback in the gateway, cached responses where safe, and degraded modes (smaller self-hosted model).
- **GPU capacity is not elastic in an outage**: static stability for inference means pre-reserved capacity in the failover region (expensive), or accepting degraded service tiers.
- **Agent tool permissions** come from identity providers. Cache tokens and fail closed safely when IdP is down.

## Failure modes

Router with complex logic (becomes the outage); shared DB "just for config" across all cells; deploying to all cells at once; cells too big to rebuild; failover plans that need instance launches in the middle of a regional incident.

## Interview angle

- **Architect:** draw cells, router, cell size, tenant moves, global services.
- **Director:** cells as an organizational unit (on-call, capacity), cost of redundancy vs blast radius, provider-concentration risk, the 2025 us-east-1 case as a lesson.

## Check yourself

:::quiz
```yaml
- q: "What does static stability mean?"
  options: ["No deploys", "The system keeps serving during an impairment without needing changes", "Constant CPU", "Using static IPs"]
  answer: 1
  why: "Pre-provisioned capacity and cached state remove dependence on control planes during failures."
- q: "Shuffle sharding primarily protects against…"
  options: ["Disk failure", "One tenant's bad traffic affecting many others", "Clock skew", "DNS TTLs"]
  answer: 1
  why: "Random small subsets make full overlap between tenants rare."
```
:::

## Connections

Prerequisites: Concepts 12, 13. Used in: SD 02 rung 5–6, SD 11, SD 12, SD 17; AI 03, AI 04.

## Sources

See frontmatter.
