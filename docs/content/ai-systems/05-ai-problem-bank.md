---
title: AI system design problem bank
slug: ai-problem-bank
track: ai-systems
order: 5
level: principal
minutes: 20
summary: Fifteen AI/agentic design problems with scale variants and level-specific follow-ups. Same template as the System Design problem bank.
tags: [practice, ai, interview]
updated: 2026-12-11
---

Uses the template from `system-design/14-problem-bank.md`.

1. **Enterprise knowledge assistant** (RAG over Drive/Slack/Jira for 50K employees; ACLs, freshness, citations, evals)
2. **Customer-support agent** that resolves tickets with tools (refunds with approvals, escalation, CSAT eval)
3. **Code-review / coding agent platform** (repo indexing, sandboxed execution, PR creation, cost per PR)
4. **AI search for an e-commerce catalogue** (100M SKUs, hybrid retrieval, personalization, latency < 300 ms)
5. **Semantic cache & model gateway** for a company spending $1M/month on LLM APIs
6. **Document-processing pipeline** (10M PDFs/day: parse, extract fields, validate, human review queue)
7. **Agent memory service** (per-user memory for 100M users: write policy, privacy, retrieval, deletion)
8. **Multi-agent research system** (parallel researchers, synthesis, citations, budget control)
9. **Real-time voice agent** (ASR → LLM → TTS < 800 ms round trip; barge-in; telephony scale)
10. **LLM evaluation platform** (datasets, judges, regression gates, online sampling)
11. **Recommendation system with LLM re-ranking** (candidate gen → ranking → LLM explanations)
12. **Text-to-SQL analytics agent** over a 5 PB lakehouse (semantic layer, guardrails, cost limits per query)
13. **Fraud/risk copilot** (streaming features + LLM investigation summaries + audit)
14. **Fine-tuning & serving platform** for 1,000 customer-specific adapters (LoRA multiplexing)
15. **Agentic workflow automation platform** (Zapier-like with LLM steps: durable execution, MCP connectors, multi-tenant isolation)

## Worked example sketch — #1 Enterprise knowledge assistant (50K employees)
- **Ingest:** connectors (webhooks + periodic sync) → raw (S3) → parse → chunk → embed (versioned) → hybrid index partitioned by tenant/department; ACLs as metadata synced on permission-change events.
- **Query:** auth → query rewrite → ACL-filtered hybrid retrieval (top 100) → rerank (top 10) → context assembly with citations → LLM via gateway (prompt caching) → answer + sources → feedback.
- **Scale:** 50K users × 10 queries/day ≈ 6 QPS avg, ~30 peak. Easy for compute. The hard parts are **freshness, permissions and quality**. Corpus 20M chunks → HNSW in a managed vector DB or OpenSearch.
- **Evals:** 300 golden questions per department, nightly; groundedness + citation accuracy thresholds gate deploys.
- **Follow-ups:** *EM* rollout plan by department; *Director* build vs buy (vendor assistants) and data-governance sign-off; *Architect* ACL propagation latency and its failure mode.
