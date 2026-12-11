---
title: Product Requirements — ScaleAtlas
status: draft-v1
owner: Dharmpal
---

# ScaleAtlas — PRD

## 1. Problem

Most system-design prep stops at "add a load balancer, a cache and a read replica". Senior interviews (EM, Director, Principal, Architect at big tech) go further:

- *"Now it's 10 PB and a trillion events a day. What breaks first?"*
- *"Replicate across two regions. How do you handle conflicting writes? What's your RPO/RTO?"*
- *"You sharded by user_id. Where does shared/global data live? How do you do cross-shard queries and re-shard without downtime?"*
- *"Why that database? What would make you switch?"*

Engineers who have only built 10K–1M-user systems have never felt these walls. They need to **see** how an architecture changes at each order of magnitude, and **why**.

## 2. Users

| Persona | Goal | What they need from us |
|---|---|---|
| Founder/CTO (primary — the owner) | Design products that won't need a rewrite at 100× | Scale ladder, cost per rung, "what to build now vs later" |
| EM / Director candidate | Pass design + leadership rounds | Problem bank with EM/Director angles, trade-off narration, org/cost/risk framing |
| Principal / Architect candidate | Deep internals, distributed data | Protocol-level mechanics, failure modes, DB internals, multi-region |
| AI platform builder | Turn data into RAG/agent systems | Data-for-AI, RAG at scale, agent infra |

## 3. Goals (v1)

1. Teach every core concept **visually** with animated, interactive diagrams.
2. A **global Scale Slider** (1K users → 1B users; GB → EB) that re-renders the reference architecture for any lesson.
3. A searchable, filterable **Database Atlas** comparing 60+ databases by data model, consistency, scale ceiling, latency, ops cost, managed options.
4. A **Problem Bank** of 40+ design problems, each with a rung-by-rung solution and IC/EM/Director/Architect follow-ups.
5. **Practice mode**: timed mock with a whiteboard canvas + rubric self-score.
6. AI track: Data-for-AI, RAG at scale, Agentic systems, LLM inference, distributed primitives in AI.
7. **Concepts track**: 16 distributed-systems primitives, each answering *why it exists → who does it for you (AWS/GCP/Azure, behind the scenes) → how it works → when you must build it → how the giants did it → AI/agentic angle*.
8. **Cloud boundary clarity**: a responsibility matrix (🟢 Managed / 🟡 Configure / 🟠 Assemble / 🔴 Build) everywhere, so learners know when they can rely on the cloud and when (especially at PB–EB scale and multi-region) they cannot.
9. **Connected knowledge**: a concept graph linking every concept ↔ lesson ↔ problem ↔ case study; every page shows prerequisites and "used in".
10. **Capstone at the frontier**: designing an agent-era data platform from 1 PB/day to 1 EB/day, with a synthetic traffic generator and cost calculator.

## 4. Non-goals (v1)

- User accounts / payments (localStorage progress only).
- Video content.
- Live code execution sandboxes (later).

## 5. Key features

| ID | Feature | Spec |
|---|---|---|
| F1 | Lesson pages (MDX) with directives | 05-content-schema |
| F2 | Animated visuals library (~30) | 04-interactive-components |
| F3 | Global Scale Slider + reference-architecture morph | 04 §ScaleMorph |
| F4 | Database Atlas (`/compare/databases`) | 04 §DbAtlas, content/04-database-landscape |
| F5 | Problem Bank (`/practice`) | content/14 |
| F6 | Mock interview timer + rubric | 04 §MockRoom |
| F7 | Glossary with hover cards | 02 IA |
| F8 | Progress + spaced-repetition quiz | 04 §Quiz |
| F9 | Full-text search | Pagefind |
| F10 | Concepts track + ResponsibilityBadge | content/concepts, 05 §3a |
| F11 | Concept graph `/map` | 08-concept-graph |
| F12 | Cloud responsibility matrix `/cloud` | SD 17, 04 §responsibility-matrix |
| F13 | Capstone tools: ZB cost calculator, AXP-Gen traffic generator | SD 19, 04 |

## 6. Success metrics

- Owner can explain any rung of the scale ladder for 5 classic problems without notes.
- Lesson completion ≥ 60% per started lesson.
- Lighthouse Perf ≥ 90, A11y ≥ 95.

## 7. Risks

| Risk | Mitigation |
|---|---|
| Content goes stale (DB products change fast) | `sources:` with year; `/review-lesson` flags > 24 months |
| Visual scope explodes | Ship placeholders first; prioritized visual list in roadmap |
| Too shallow | Mandatory Mechanics + Failure modes sections; review command checks depth |
