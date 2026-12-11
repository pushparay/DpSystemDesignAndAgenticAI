---
title: Agentic systems architecture — scalable, safe, observable agents
slug: agentic-systems
track: ai-systems
order: 3
level: principal
minutes: 90
summary: Agent loop, tools and MCP, planning patterns, single vs multi-agent, memory (working, episodic, semantic), durable execution, state stores, sandboxing, guardrails and human approval, cost and latency control, evaluation, and running millions of agent sessions.
prerequisites: [rag-at-scale, system-design/streaming, system-design/app-layer]
visuals: [agent-loop, context-assembly]
tags: [agents, mcp, tools, memory, durable-execution, guardrails, multi-agent]
sources:
  - { title: "Model Context Protocol specification", url: "https://modelcontextprotocol.io/", year: 2026 }
  - { title: "Building effective agents (Anthropic)", url: "https://www.anthropic.com/research/building-effective-agents", year: 2024 }
  - { title: "ReAct: Synergizing Reasoning and Acting in Language Models", url: "https://arxiv.org/abs/2210.03629", year: 2022 }
  - { title: "Temporal documentation (durable execution)", url: "https://docs.temporal.io/", year: 2026 }
updated: 2026-12-11
---

## Learning goals
- Decide workflow vs agent vs multi-agent for a task.
- Design the agent runtime: loop, tool layer, memory, state, sandbox, approvals.
- Make agents durable (survive crashes mid-task), observable and cost-bounded.
- Scale to millions of concurrent sessions and long-running (hours/days) tasks.

## Intuition
An agent is **a loop around a model that can take actions**. The model is the least deterministic part, so the engineering goes into everything around it: tools with clear contracts, state that survives failures, budgets, permissions and evaluation. Start with the simplest thing (a fixed workflow with LLM steps) and give the model control only where its flexibility pays for the extra risk.

## Mechanics

### 1. Spectrum
Single LLM call → **workflow** (prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer; deterministic control flow) → **agent** (model chooses next step/tool until done) → **multi-agent** (specialized agents with handoffs or a supervisor). Use the least autonomous option that works.

### 2. The loop

:::visual{id="agent-loop" caption="Plan → act → observe → reflect, with token/$/step budgets, guardrail checks and an approval gate."}
:::

```
while not done and budget_ok:
    context = assemble(system, task, memory.recall(), recent_steps, tool_results)
    action  = model(context)                 # text or tool_call(s)
    guard(action)                            # policy, permissions, PII, risk tier
    if action.requires_approval: await human()
    result  = tools.execute(action, sandbox, idempotency_key)
    log(step, action, result, tokens, cost)  # trace
    memory.write(salient(result))
```

### 3. Tools & MCP
- Tools are **APIs designed for models**: clear names, typed params, small outputs, actionable errors, pagination, idempotency keys for writes, dry-run mode.
- **Model Context Protocol (MCP):** standard client-server protocol to expose tools, resources and prompts to any compatible agent; enables a tool ecosystem and central governance (auth, audit, rate limits) via MCP gateways.
- Tool count: tens of tools degrade selection. Use tool search/retrieval, namespacing, or sub-agents.
- Code execution as a universal tool: sandboxed (Firecracker microVMs, gVisor, containers) with network allowlists and resource quotas.

### 4. Memory
| Type | Store | Notes |
|---|---|---|
| Working (scratchpad) | in-context | summarize/compact as it grows |
| Session state | Postgres/Redis/durable workflow state | step history, plan, artifacts |
| Episodic (past runs) | vector + relational | "what happened last time" |
| Semantic (facts/preferences) | KV/doc store with provenance | user-controllable, deletable |
| Procedural (skills) | versioned files/prompts | reusable instructions |
Write policies matter more than read: what gets stored, who can see it, how it expires.

### 5. Durable execution & state
Long tasks crash, time out, or wait on humans. Run agent steps inside a **durable workflow engine** (Temporal, Restate, AWS Step Functions, Inngest, DBOS) or an event-sourced state machine: each LLM call and tool call is a recorded activity, so resumption replays from the log without re-running side effects. Checkpoint after every step; make tool writes idempotent.

### 6. Multi-agent patterns
Supervisor/worker, handoff (triage → specialist), debate/critique, planner-executor, parallel researchers with a synthesizer. Costs: more tokens (often several × a single agent), coordination failures, harder debugging. Use when tasks are parallelizable or need distinct tool sets/permissions.

### 7. Safety & governance
- **Least privilege:** per-user delegated credentials; scoped tokens; tool allowlists per agent.
- **Risk tiers:** read-only (auto) → reversible writes (auto + log) → irreversible/external (human approval).
- **Prompt injection:** treat tool outputs and retrieved content as data; separate channels; output filters; never let fetched content grant permissions.
- **Audit:** full trace of every step; replayable.

### 8. Scaling the runtime
- Sessions are **stateful, long-lived and bursty**. Separate the stateless orchestrator workers from durable state; scale workers on queue depth.
- Model calls dominate latency/cost: parallelize independent tool calls, cache prompts (stable prefix first), route easy steps to small models, stream partial output.
- Concurrency limits per tenant and per provider (rate limits), with backpressure and priority queues.
- Event-driven triggers (webhooks, schedules, CDC) start agents; results flow back via events.
- **Cost controls:** per-run budget (tokens, $, steps, wall time), circuit breakers on loops, per-tenant quotas.

```mermaid
flowchart LR
  T[Triggers: chat, API, webhook, schedule] --> Q[[Task queue]]
  Q --> W[Orchestrator workers]
  W <--> S[(Durable state / event log)]
  W --> G[Model gateway: routing, caching, quotas]
  G --> M1[Frontier model] & M2[Small model]
  W --> TG[Tool gateway / MCP: auth, audit, rate limits]
  TG --> T1[Internal APIs] & T2[SaaS tools] & T3[Code sandbox] & T4[Retrieval]
  W --> MEM[(Memory stores)]
  W --> OBS[Tracing + evals]
  W --> H[Human approval inbox]
```

### 9. Evaluation & observability
Task success rate on a scenario suite, tool-call accuracy, steps per task, cost per task, latency, safety violations; trajectory-level traces (OpenTelemetry GenAI conventions, LangSmith, Langfuse, Phoenix, Braintrust); offline evals in CI + online sampling with LLM-as-judge calibrated against human labels.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "Prototype", do: "Single agent, 3–5 tools, in-memory state, manual testing" }
- { rung: "Product (10K users)", do: "Durable state in Postgres, tool gateway, budgets, traces, eval suite of 50 scenarios" }
- { rung: "1M users", do: "Durable execution engine, model routing + prompt caching, per-tenant quotas, approval workflows, MCP gateway" }
- { rung: "100M users / millions of concurrent runs", do: "Cells per region, priority queues, provider failover, sandbox fleets, continuous evals, cost per task as a top-level KPI" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| Workflow | Steps known; reliability critical | Open-ended tasks |
| Single agent | Open-ended, one domain | Needs very different permissions per step |
| Multi-agent | Parallel research, distinct roles | Cost/latency-sensitive simple tasks |
| Durable engine | Long-running, side-effectful | Sub-second single-turn calls |
:::

## Failure modes
Infinite loops; tool error spirals; duplicated side effects on retry; context bloat; prompt injection via tool output; silent quality regression after a model update; runaway cost from one tenant.

## Interview angle
- **IC:** loop + tool design + idempotency.
- **Architect:** runtime architecture above, state model, safety tiers.
- **Director:** build platform vs frameworks/vendors, eval and governance as org capabilities, unit economics per task.

## Check yourself
:::quiz
```yaml
- q: "An agent crashed after charging a card but before recording it. Best prevention?"
  options: ["Retry the whole run", "Durable execution with recorded activities + idempotency keys on the charge tool", "Bigger model", "Lower temperature"]
  answer: 1
  why: "Replay resumes from the log; the idempotency key prevents a double charge."
```
:::

## Sources
See frontmatter.
