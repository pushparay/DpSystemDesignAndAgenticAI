---
title: Leadership interview playbook — EM, Director, Principal, Architect rounds
slug: leadership-playbook
track: system-design
order: 15
level: principal
minutes: 45
summary: How senior design rounds are scored, a 45-minute script, signals by level, narration templates for trade-offs, and how to recover when you've never built at that scale.
tags: [interview, leadership, em, director, architect]
updated: 2026-12-11
---

## What changes with level

| Level | Interviewer is checking | You must show |
|---|---|---|
| Senior IC | Correct design, depth in 1–2 areas | Estimation, data model, APIs, one deep dive |
| Staff/Principal | Ambiguity handling, multiple deep dives, evolution | Scale ladder, failure modes, consistency per operation |
| Architect | Cross-system coherence, long-term evolvability | Invariants, contracts, migration paths, platform thinking |
| EM | Can you run the team that builds it | Phasing, staffing, risk, operational ownership, trade-offs vs deadlines |
| Director | Org + portfolio + money | Build vs buy, cost curves, org design, reliability investment, vendor/licence risk |

## The 45-minute script

1. **(0–5) Requirements:** functional, non-functional (latency, availability, consistency, residency), and *scale* (users, data, growth). Ask "what scale should I design for, today's or 3 years out?"
2. **(5–10) Estimates:** QPS, storage, bandwidth. State the 2–3 numbers that will drive the design.
3. **(10–20) High-level design at the requested rung,** plus one sentence on the rung below ("at 1M this is one Postgres; here's why we need more").
4. **(20–35) Deep dives** (let interviewer pick, or propose the riskiest): data partitioning, consistency/multi-region, hot keys, pipeline correctness.
5. **(35–42) Failure modes & evolution:** region loss, bad deploy, 10× growth, what you'd monitor.
6. **(42–45) Leadership wrap:** phasing, team, cost, risks.

## Narration templates

- **Trade-off:** "Option A gives X at the cost of Y; B gives Z but W. Given requirement R, I pick A, and I'd revisit if metric M crosses T."
- **Scale jump:** "At this scale the first thing to break is ___ because ___ (number). The cheap fix buys ~10×: ___. The structural fix is ___, which is a ___-month migration done in these phases: ___."
- **Unknown territory (petabytes you've never run):** "I haven't operated a PB-scale system myself. Here's how I'd reason about it from first principles and published designs: Netflix runs a 1 EB Iceberg lakehouse, Discord keeps trillions of messages on ScyllaDB, Uber's Docstore holds tens of PB on MySQL." Being honest and reasoning from public evidence is what interviewers want to see.

## EM-specific prompts to rehearse
- Team of 6, 2 quarters, migrate monolith DB to sharded. Plan it.
- An outage took down checkout for 2 hours. Walk through the response and what changes.
- Product wants multi-region in 1 quarter. Negotiate.

## Director-specific prompts
- Infra cost grew 3× in a year. What do you do?
- Build our own vector/search/streaming platform or buy?
- Reliability vs feature velocity: how do you allocate the next 4 quarters?

## Architect-specific prompts
- Define the invariants and contracts so 30 teams can evolve independently for 5 years.
- Consolidate 9 databases to 3. Plan and risks.
- Design the tenancy model for enterprise + SMB with data residency.

## Self-scoring rubric (used in MockRoom)
| Dimension | 1 | 3 | 5 |
|---|---|---|---|
| Requirements | jumped in | listed some | prioritized + quantified |
| Estimation | none | rough | drove decisions |
| Design | boxes | coherent | coherent at multiple rungs |
| Depth | shallow | 1 deep dive | 2+ with failure modes |
| Trade-offs | none | named | quantified with triggers |
| Leadership | none | mentioned team | phasing, cost, risk, org |
