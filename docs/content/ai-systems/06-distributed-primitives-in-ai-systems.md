---
title: Distributed systems primitives inside AI & agentic systems
slug: primitives-in-ai
track: ai-systems
order: 6
level: principal
minutes: 90
summary: Every concept from the Concepts track, mapped onto training clusters, inference fleets, RAG and agent runtimes. What breaks without it, who provides it today (cloud, framework, or you), and how frontier labs and hyperscalers apply it.
prerequisites: [concepts/index, llm-serving, agentic-systems]
visuals: [ai-primitives-map, kv-aware-routing, checkpoint-pipeline, straggler-sim, agent-saga]
tags: [ai-infra, training, inference, agents, rag, distributed-systems]
sources:
  - { title: "Master KV cache aware routing with llm-d (Red Hat)", url: "https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference", year: 2025 }
  - { title: "CacheRoute: Planned Prefix-Affinity Routing for Large-Scale LLM Serving (Meta)", url: "https://arxiv.org/pdf/2608.19677", year: 2026 }
  - { title: "Meta's AI storage blueprint at scale", url: "https://engineering.fb.com/2026/07/01/data-infrastructure/metas-ai-storage-blueprint-at-scale/", year: 2026 }
  - { title: "The Llama 3 Herd of Models (training infrastructure & reliability sections)", url: "https://arxiv.org/abs/2407.21783", year: 2024 }
  - { title: "Deduplicating Training Data Makes Language Models Better", url: "https://arxiv.org/abs/2107.06499", year: 2021 }
  - { title: "Amazon S3 Vectors GA", url: "https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available", year: 2025 }
updated: 2026-12-11
---

## Learning goals

- For each distributed-systems concept, name where it appears in AI systems and what fails without it.
- Distinguish what model providers, clouds and frameworks handle vs what your platform team must build.
- Design AI infrastructure answers in interviews using the same rigour as classic system design.

## Intuition

AI systems are distributed systems with three unusual properties:
1. **Expensive, stateful workers.** A GPU holds weights and KV cache, and a request's cost depends on what that GPU already holds.
2. **Synchronous fleets.** Training waits for the slowest of thousands of GPUs.
3. **Non-deterministic actors.** Agents decide their own next action, so the *infrastructure* must provide the determinism (idempotency, durable state, budgets).

## The map

:::visual{id="ai-primitives-map" caption="Rows: concepts. Columns: training, inference, RAG, agents. Click a cell for the mechanism, the failure without it, and who provides it."}
:::

| Concept | Training | Inference | RAG | Agents |
|---|---|---|---|---|
| **Consistent hashing / affinity** (C01) | data shard → worker | prefix/KV-cache-aware routing; LoRA adapter placement | tenant → index shard | session → worker with warm sandbox |
| **Consensus** (C02) | rendezvous/elastic membership, checkpoint manifest commit | model registry & rollout state | index version pointer | workflow ownership, task claiming |
| **Quorums & replication** (C03) | two-tier checkpoints (fast local, durable async) | replicated model weights cache | vector replicas & read-your-writes | working memory durability |
| **Clocks & ordering** (C04) | event-time features, no label leakage | request tracing | doc version ordering | causal trace of steps |
| **Transactions/sagas** (C05) | dataset version + manifest atomic swap | blue/green model swaps | re-index then flip pointer | multi-tool workflows with compensations |
| **Leases & fencing** (C06) | rank 0 writer generation | — | single indexer per partition | zombie worker after slow LLM call |
| **Gossip & failure detection** (C07) | straggler/bad-GPU detection | outlier ejection on TTFT | — | provider health in gateway |
| **CRDTs** (C08) | — | — | collaborative KB edits | shared multi-agent memory |
| **Erasure coding** (C09) | checkpoints & datasets on object storage | weight distribution | vectors on object storage | artifact storage |
| **Sketches** (C10) | MinHash near-dedup of corpora | HLL/t-digest telemetry | skip unchanged chunks | cost & tool usage analytics |
| **Idempotency** (C11) | re-run safe data jobs | request ids for retries | upsert by (doc, chunk, version) | **every tool call** |
| **Load balancing** (C12) | — | P2C + cache-aware + disaggregated prefill/decode | query routing across corpora | model cascade routing |
| **Admission control** (C13) | job queues, quotas | KV-memory-aware admission, token budgets | backfill throttling | step/token/$ budgets, loop breakers |
| **Merkle/anti-entropy** (C14) | dataset provenance roots | — | source ↔ index reconciliation | hash-chained audit logs |
| **Metadata at scale** (C15) | dataset/ckpt manifests | model/adapter catalog | index segment catalog | run catalog (billions of runs) |
| **Cells & static stability** (C16) | failure domains per pod/rack | AI platform cells, multi-provider fallback | per-tenant index isolation | per-cell runtimes, sandbox fleets |

## Deep dives

### A. Training clusters (10K–100K+ GPUs)

:::visual{id="straggler-sim" caption="1,024 GPUs in an all-reduce; one slows by 20%; step time follows the slowest. Toggle straggler detection and hot spares."}
:::

- **Synchronous collectives** (all-reduce/all-gather) make the job as fast as the slowest rank. Gray failures (C07) such as a slow NIC, thermal throttling or a flaky link cost the whole cluster. Large labs run continuous health checks and cordon bad hosts. Published large-scale training reports describe frequent interruptions from hardware faults at this scale, which is why **fast restart from checkpoint** is a core design goal.
- **Elastic membership & rendezvous** use a consistent store (etcd/c10d) (C02) to agree on world size and ranks after failures.
- **Checkpointing** (C03, C09):

:::visual{id="checkpoint-pipeline" caption="GPU memory → host memory snapshot → local NVMe → async upload to erasure-coded object storage; restore reads in parallel."}
:::

  Two-tier: snapshot to host RAM/NVMe in seconds (GPUs resume), then upload asynchronously to object storage. Commit a **manifest** atomically (C05) only after all shards are durable, and fence stale generations (C06). Meta trained Llama directly over its Tectonic block layer and describes a storage blueprint tuned for the pace of frontier-model releases.
- **Data loading at PB scale:** streaming shards from object storage, deterministic shuffling with seeds, MinHash near-dedup upstream (C10), dataset versions as Iceberg/Lance manifests (C15) for reproducibility.
- **Who provides what:** clouds give GPUs, fast networks (EFA/RoCE/InfiniBand), managed Slurm/K8s (SageMaker HyperPod, GKE, Azure CycleCloud), and object storage. **You** build health automation, checkpoint orchestration, data pipelines and job-level recovery. Frontier labs build much of the rest.

### B. Inference fleets

:::visual{id="kv-aware-routing" caption="Shared system prompts across requests: compare round-robin, prefix hashing with bounded load, and KV-index scoring for TTFT, throughput and hit rate."}
:::

- **State-aware routing (C01, C12):** an LLM replica's value depends on its KV cache. Projects like llm-d add an endpoint picker that scores pods by cached prefix overlap plus load. Meta's CacheRoute research reports KV hit rate rising from ~64% to ~93% and 2.3× the QPS of the strongest baseline at a fixed p99, while warning that affinity can create load skew. **Bounded-load consistent hashing is the right mental model.**
- **Disaggregated prefill/decode:** separate pools and schedulers. KV transfer between them is a data-movement problem (RDMA/NVLink), so keep it inside a failure domain.
- **Admission control (C13):** admit by KV memory headroom; prioritize interactive over batch; shed or downgrade under pressure.
- **Model rollout (C02, C05):** registry with strong consistency; canary per cell; atomic pointer flips; rollback.
- **Multi-provider gateway (C16):** treat each LLM API as a dependency with outlier detection (C07), retry budgets and fallbacks.

### C. RAG at scale

- **Sharding vector indexes** by tenant (isolation, easy delete) or by hash (balance) (C01); replicas for QPS (C03).
- **Freshness contract:** CDC → embed → upsert with idempotent keys (C11); the user who just uploaded a doc gets read-your-writes via index version tokens.
- **Re-embedding a corpus** = build a new index then flip the pointer (C05), with a backfill under admission control (C13).
- **Reconciliation:** source doc set vs indexed set per tenant via sketches/Merkle (C10, C14).
- **Cost tiering:** hot ANN for recent/high-QPS tenants; object-storage vectors (e.g. S3 Vectors, up to 2B vectors per index) for long-tail corpora (C09).

### D. Agent runtimes

:::visual{id="agent-saga" caption="An agent books flight → hotel → charges card; crash after charge; durable replay skips completed steps; compensation on hotel failure."}
:::

- **Durable execution** = event-sourced workflow history (C02/C15) + leases with fencing for workers (C06) + idempotent activities (C11) + sagas with compensations (C05).
- **Budgets & loop breakers** (C13): per-run max steps, tokens, dollars and wall time; per-tool circuit breakers.
- **Shared memory between agents** (C08): OR-Set of facts with provenance, per-slot registers; never concurrent overwrite of one text blob.
- **Causality** (C04): span ids + HLC timestamps make multi-agent traces replayable.
- **Exhaust** goes to the AXP platform (SD 19) with run catalog metadata (C15).
- **Cells** (C16): per-cell runtimes, sandboxes, vector shards and gateway quotas so a runaway tenant or poisoned tool stays contained.

## Who provides what (2026 snapshot; verify before relying)

| Need | Cloud / vendor | Frameworks / OSS | You build |
|---|---|---|---|
| GPU fleet, networking, managed clusters | AWS/GCP/Azure/CoreWeave etc. | Slurm, Kubernetes, Ray | Health automation, scheduling policy |
| Checkpoint storage | Object storage, parallel file systems (FSx for Lustre, Managed Lustre, Azure Managed Lustre) | PyTorch DCP, orbax | Two-tier orchestration, manifests |
| Inference serving | Bedrock, Vertex, Azure AI Foundry, provider APIs | vLLM, SGLang, TensorRT-LLM, llm-d, NVIDIA Dynamo | Routing policy, gateway, multi-provider fallback |
| Vector search | Managed vector DBs, S3 Vectors, OpenSearch | pgvector, Milvus, Qdrant, LanceDB | Tenancy, freshness, re-embed workflow |
| Durable agents | Step Functions, Durable Functions, Temporal Cloud | Temporal, Restate, LangGraph persistence | Tool idempotency, compensations, budgets, memory policy |
| Telemetry | Observability SaaS | OpenTelemetry GenAI conventions | Exhaust platform at scale (SD 19) |

## Interview angle

- **Architect:** "Design an inference platform for 100M users": routing (cache-aware + bounded load), admission control by KV memory, cells, multi-provider fallback, rollout.
- **Training-infra roles:** stragglers, checkpoint pipeline, elastic membership, data loader determinism.
- **EM/Director:** which layers to buy (GPUs, serving engines) vs build (routing policy, gateway, durable agents, exhaust platform); GPU capacity as a static-stability problem.

## Check yourself

:::quiz
```yaml
- q: "Why does one slow GPU hurt a whole synchronous training job?"
  options: ["It corrupts weights", "Collectives wait for the slowest rank each step", "It uses more memory", "It changes learning rate"]
  answer: 1
  why: "All-reduce completes only when every rank contributes."
- q: "Best mental model for LLM prefix-cache routing?"
  options: ["Pure round-robin", "Consistent hashing on prefix with bounded load plus queue awareness", "Random", "Sticky sessions forever"]
  answer: 1
  why: "Maximize cache hits without overloading the replicas that hold popular prefixes."
- q: "An agent crashes after charging a card. Which primitives prevent a double charge on resume?"
  options: ["CRDTs", "Durable workflow history + idempotency key on the charge tool", "Bloom filters", "Anycast"]
  answer: 1
  why: "Replay skips recorded steps; the idempotency key protects partially completed activities."
```
:::

## Sources

See frontmatter.
