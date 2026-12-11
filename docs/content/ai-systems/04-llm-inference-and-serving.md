---
title: LLM inference & serving infrastructure
slug: llm-serving
track: ai-systems
order: 4
level: principal
minutes: 70
summary: Prefill vs decode, KV cache and paged attention, continuous batching, speculative decoding, quantization, parallelism, disaggregated serving, model gateways, routing, caching, GPU capacity planning, and API vs self-host economics.
prerequisites: [agentic-systems]
visuals: [kv-cache, continuous-batching]
tags: [inference, gpu, vllm, kv-cache, batching, routing]
sources:
  - { title: "Efficient Memory Management for LLM Serving with PagedAttention (vLLM)", url: "https://arxiv.org/abs/2309.06180", year: 2023 }
  - { title: "Fast Inference from Transformers via Speculative Decoding", url: "https://arxiv.org/abs/2211.17192", year: 2022 }
  - { title: "DistServe: Disaggregating Prefill and Decoding", url: "https://arxiv.org/abs/2401.09670", year: 2024 }
updated: 2026-12-11
---

## Learning goals
- Explain where latency and cost come from in LLM serving (TTFT, TPOT, throughput).
- Size GPU capacity for a target load.
- Design a model gateway with routing, caching, fallbacks and quotas.
- Decide API vs self-hosted with numbers.

## Mechanics
### 1. Two phases
- **Prefill:** process the whole prompt in parallel, compute-bound → determines **time to first token (TTFT)**.
- **Decode:** one token at a time, memory-bandwidth-bound → determines **time per output token (TPOT)**.

### 2. KV cache

:::visual{id="kv-cache" caption="Watch the KV cache grow per token; paged blocks avoid fragmentation."}
:::

KV memory per token ≈ 2 × layers × kv_heads × head_dim × bytes. Long contexts × many concurrent sequences ⇒ KV cache, not weights, limits batch size. **PagedAttention** (vLLM) allocates KV in blocks to cut waste; **prefix caching** reuses KV for shared prompt prefixes (system prompts, documents). That is why provider prompt caching is cheaper and faster.

### 3. Batching

:::visual{id="continuous-batching" caption="Requests join and leave the batch every step; throughput climbs without hurting latency much."}
:::

Static batching wastes slots; **continuous (in-flight) batching** schedules at token granularity. **Chunked prefill** interleaves prefill with decode to protect TPOT.

### 4. Making it faster/cheaper
Quantization (FP8, INT8, INT4/AWQ/GPTQ), speculative decoding (draft model / Medusa / EAGLE), FlashAttention kernels, tensor/pipeline/expert parallelism for big and MoE models, **disaggregated prefill/decode** on separate GPU pools, smaller distilled models for easy traffic.

### 5. Serving stack
Engines: vLLM, SGLang, TensorRT-LLM, TGI, llama.cpp (edge). Orchestration: KServe, Ray Serve, NVIDIA Dynamo/Triton, Kubernetes with GPU autoscaling. Managed: Bedrock, Vertex AI, Azure AI Foundry, provider APIs.

### 6. Model gateway (every serious AI platform has one)
Unified API, auth & per-tenant quotas, **routing** (by task difficulty/cost/latency; cascade small → large), **fallbacks** across providers/regions, retries with budgets, response & semantic caching, prompt caching awareness, PII redaction, logging/tracing, cost attribution. (LiteLLM, Portkey, Kong AI Gateway, Cloudflare AI Gateway, or in-house.)

### 7. Capacity planning (rough method)
1. Measure per-GPU throughput for your model at your prompt/output lengths and latency SLO (tokens/s at p95 TTFT ≤ X).
2. Peak tokens/s needed = peak requests/s × (avg input + output tokens), separately for prefill and decode.
3. GPUs = peak / per-GPU throughput × headroom (1.3–2) × redundancy (N+1 per zone/region).
4. Compare to API cost: tokens/month × price. Self-hosting usually wins only with **high, steady utilization**, strict data control, or custom/fine-tuned open models.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "Prototype", do: "Provider API directly" }
- { rung: "Product", do: "Gateway with fallbacks, prompt caching, budgets, traces" }
- { rung: "Large", do: "Routing cascades, batch APIs for offline, selective self-hosting of open models for high-volume tasks" }
- { rung: "Hyperscale", do: "Own GPU fleet, disaggregated serving, custom kernels, multi-region capacity management" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| API | Speed, frontier quality, spiky load | Very high steady volume on simple tasks |
| Self-host open model | Steady volume, data control, fine-tuning | Small team, spiky load |
| Small-model routing | Many easy requests | Quality-critical every request |
:::

## Failure modes
KV-cache OOM under long prompts; noisy-neighbour tenants starving others; provider outage without fallback; cache keys ignoring user permissions; GPU idle cost from over-provisioning.

## Interview angle
- **Architect:** TTFT/TPOT budgets, gateway design, routing policy.
- **Director:** GPU capex/opex, provider concentration risk, unit economics.

## Check yourself
:::quiz
```yaml
- q: "Which phase dominates time-to-first-token?"
  options: ["Decode", "Prefill", "Tokenization", "Sampling"]
  answer: 1
  why: "The whole prompt must be processed before the first output token."
```
:::

## Sources
See frontmatter.
