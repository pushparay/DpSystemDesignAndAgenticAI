---
title: Reliability, observability & cost (FinOps)
slug: reliability-cost
track: system-design
order: 12
level: advanced
minutes: 50
summary: SLIs/SLOs/error budgets, incident management, observability at scale (metrics, logs, traces, cardinality), disaster recovery tiers, security & compliance basics, and cost engineering per rung.
prerequisites: [app-layer]
visuals: []
tags: [slo, observability, incident, dr, finops, security]
sources:
  - { title: "Google SRE Book — Service Level Objectives", url: "https://sre.google/sre-book/service-level-objectives/", year: 2017 }
  - { title: "OpenTelemetry documentation", url: "https://opentelemetry.io/docs/", year: 2026 }
  - { title: "FinOps Framework", url: "https://www.finops.org/framework/", year: 2025 }
updated: 2026-12-11
---

## Learning goals
- Define SLIs/SLOs from user journeys and run on error budgets.
- Design observability that survives 1B-user cardinality and cost.
- Choose DR tiers by RPO/RTO and cost.
- Present a cost model per rung; know the top 5 cost levers.

## Mechanics
### SLOs
SLI = good events / valid events (e.g. checkout requests < 500 ms and non-5xx). SLO = 99.9% over 28 days. **Error budget** = 0.1% → if burned, freeze risky launches. Alert on **burn rate** (multi-window: 1 h at 14.4× and 6 h at 6×), not raw thresholds.

### Observability
- **Metrics** (Prometheus/Mimir/VictoriaMetrics/Datadog): cheap aggregates; **cardinality** (labels × values) is the cost driver. Never label by user_id.
- **Logs:** structured JSON, sampling, tiered retention (hot 7 d, cold in object storage + ClickHouse/Loki/OpenSearch).
- **Traces:** OpenTelemetry, tail-based sampling (keep errors and slow traces).
- **Profiles** (continuous profiling) for cost and latency.
- **RED** (rate, errors, duration) for services, **USE** (utilization, saturation, errors) for resources.

### Incidents
Severity levels, incident commander, comms lead, timeline, blameless postmortems with action items tracked to done. Common root causes at scale: config changes, deploys, certificate expiry, capacity, dependency failures, retry storms, DNS.

### DR tiers
| Tier | Pattern | RPO | RTO | Cost |
|---|---|---|---|---|
| Backup & restore | snapshots cross-region | hours | hours–days | $ |
| Pilot light | data replicated, minimal compute | minutes | tens of minutes | $$ |
| Warm standby | scaled-down full stack | seconds–minutes | minutes | $$$ |
| Multi-site active-active | full capacity in ≥2 regions | ~0 | ~0 | $$$$ |

### Security & compliance (design-round essentials)
AuthN (OIDC), AuthZ (RBAC/ABAC/ReBAC, e.g. Zanzibar-style for sharing), secrets management, encryption at rest/in transit, KMS per tenant for enterprise, audit logs, PII classification, data residency (GDPR, India DPDP), deletion pipelines (right to be forgotten across lake + backups).

### Cost engineering
Top levers: (1) right-size + autoscale + commit discounts/savings plans, (2) spot for stateless/batch, (3) storage tiering + retention, (4) cross-AZ/region traffic reduction, (5) caching to shrink DB tiers, (6) Graviton/ARM, (7) delete unused data/services. Unit economics: **cost per 1K requests, per active user, per TB stored/scanned**. Show it in reviews.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "≤1M", do: "Uptime checks, error tracking, basic dashboards, backups tested" }
- { rung: "10M", do: "SLOs per critical journey, on-call rotation, OTel tracing, warm standby plan" }
- { rung: "100M", do: "Burn-rate alerts, chaos testing, cost attribution per team, pilot-light/warm DR" }
- { rung: "1B", do: "Active-active, game days, observability as a platform with its own budget, FinOps team" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| SaaS observability (Datadog etc.) | Speed, small platform team | Very high volume (cost) |
| Self-hosted OSS stack | Huge volume, platform team | Small team |
:::

## Failure modes
Alert fatigue; dashboards nobody owns; DR plan never exercised; observability bill > infra bill; cardinality explosion from a single label.

## Interview angle
- **Director:** reliability as a portfolio — where to spend the next nine, cost per nine, org practices (error budgets, postmortem culture).
- **EM:** on-call health metrics (pages/week, MTTR), runbooks.

## Check yourself
:::quiz
```yaml
- q: "A 99.9% monthly SLO allows roughly how much downtime per 30 days?"
  options: ["4.3 min", "43 min", "4.3 h", "7.2 h"]
  answer: 1
  why: "0.1% × 43,200 min ≈ 43 min."
```
:::

## Sources
See frontmatter.
