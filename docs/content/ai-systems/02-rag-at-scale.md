---
title: RAG at scale — retrieval from 10K to 10B chunks
slug: rag-at-scale
track: ai-systems
order: 2
level: principal
minutes: 80
summary: Chunking, embeddings, ANN indexes (HNSW, IVF, DiskANN, PQ), hybrid search, reranking, query rewriting, context assembly, GraphRAG, freshness, multi-tenancy, caching, evaluation and cost.
prerequisites: [data-for-ai]
visuals: [rag-pipeline, ann-index, context-assembly]
tags: [rag, vector-search, hnsw, reranking, evals]
sources:
  - { title: "Efficient and robust approximate nearest neighbor search using HNSW (Malkov & Yashunin)", url: "https://arxiv.org/abs/1603.09320", year: 2016 }
  - { title: "DiskANN (Subramanya et al., NeurIPS)", url: "https://papers.nips.cc/paper/2019/hash/09853c7fb1d3f8ee67a61b6bf4a7f8e6-Abstract.html", year: 2019 }
  - { title: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.)", url: "https://arxiv.org/abs/2005.11401", year: 2020 }
  - { title: "Amazon S3 Vectors GA", url: "https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available", year: 2025 }
updated: 2026-12-11
---

## Learning goals
- Build a production RAG pipeline and justify every stage with latency/quality/cost numbers.
- Pick and tune an ANN index (recall vs latency vs memory).
- Scale retrieval to billions of chunks with tenancy and freshness.
- Evaluate RAG systematically (retrieval and generation metrics) and run it as a CI gate.

## Intuition
RAG is **search + prompt assembly**. Most RAG failures are retrieval failures: the right chunk was never found, never ranked high enough, or never fit in the context. A better model doesn't fix that. Fix the search.

## Mechanics

:::visual{id="rag-pipeline" caption="Click each stage to see its latency and cost budget."}
:::

### 1. Chunking
Structure-aware (headings, sections, tables kept whole), 200–800 tokens with small overlap; parent-child (retrieve small, return parent section); late chunking / contextual chunk headers (prepend doc title + section path). Store chunk → doc → version lineage.

### 2. ANN indexes

:::visual{id="ann-index" caption="Watch HNSW greedy search descend layers; tweak IVF nprobe and see recall vs latency."}
:::

| Index | How | Memory | Notes |
|---|---|---|---|
| Flat (exact) | brute force | 1× | ground truth for evals; fine ≤ 1M with GPU |
| **HNSW** | layered proximity graph | high (vectors + graph in RAM) | best latency/recall; params M, efConstruction, efSearch |
| **IVF(-PQ)** | k-means clusters, probe nprobe lists; PQ compresses | low with PQ | good for billions; recall drops with compression |
| **DiskANN / Vamana** | graph on SSD, compressed in RAM | low RAM | billion-scale on one node |
| ScaNN / SOAR | anisotropic quantization | low | Google stack |
Quantization: float32 → int8/binary (32× smaller) + rescoring with full vectors. Matryoshka embeddings let you truncate dimensions.

**Filtering:** pre-filter (restrict candidates by metadata, can hurt graph traversal), post-filter (may return too few), or filtered-HNSW/partitioned indexes (per-tenant). Choose based on filter selectivity.

### 3. Hybrid retrieval & reranking
BM25 (exact terms, ids, codes) + dense vectors (semantics), fused with reciprocal rank fusion → **cross-encoder reranker** on top 50–200 → top 5–20 to the model. Reranking is usually the biggest single quality gain after decent chunking.

### 4. Query side
Query rewriting/expansion, multi-query, HyDE, decomposition for multi-hop, routing (which index / which tool / SQL vs docs), conversational condensation.

### 5. Context assembly

:::visual{id="context-assembly" caption="Fill a token budget with system prompt, memory, chunks and tool results; choose overflow strategies."}
:::

Order by relevance, dedupe near-duplicates, cite with ids, keep instructions separate from retrieved content (prompt-injection defence), compress long chunks, respect a token budget per section.

### 6. Beyond vanilla RAG
- **GraphRAG / knowledge graphs:** entity + relation extraction for multi-hop and global "summarize everything about X" questions.
- **Agentic RAG:** the model decides when/what to retrieve iteratively (see module 03).
- **Structured RAG:** text-to-SQL over a semantic layer for numbers; never let the LLM do arithmetic over retrieved text when a query can.
- **Long context vs RAG:** long windows help but cost scales with tokens and attention degrades in the middle. RAG remains the cost/precision tool; combine both.

### 7. Scaling retrieval
- **Sharding:** by tenant (isolation, deletes easy) or by hash (balance) with scatter-gather top-k merge.
- **Replicas** for QPS; **tiering:** hot tenants in RAM/HNSW, warm on SSD/DiskANN, cold on object storage (S3 Vectors: up to 2B vectors per index, ~100 ms warm queries).
- **Freshness:** streaming upserts (CDC → embed → upsert) with a freshness SLO (e.g. < 5 min); tombstones for deletes; periodic index rebuilds/compaction.
- **Caching:** query-embedding cache, retrieval-result cache, **semantic cache** for answers (risky with personalization/ACLs, so key by tenant+permissions), and provider **prompt caching** for stable prefixes.

### 8. Evaluation
- Retrieval: recall@k, MRR, nDCG on a labelled set (build it from real queries + LLM-assisted labelling + human review).
- Generation: faithfulness/groundedness, answer relevance, citation accuracy, refusal correctness.
- Online: thumbs, click-through on citations, escalation rate, cost/answer, p95 latency.
- Tools: Ragas, DeepEval, TruLens, Arize Phoenix, LangSmith, Braintrust, promptfoo. Evals run in CI on every prompt/model/index change.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "10K chunks", do: "pgvector flat/HNSW, top-5, no reranker; manual evals" }
- { rung: "10M", do: "HNSW + BM25 hybrid, reranker, metadata filters, eval set of 200+ queries" }
- { rung: "1B", do: "Sharded/quantized indexes, tenant partitioning, tiered storage, streaming freshness, semantic cache" }
- { rung: "10B+", do: "DiskANN/IVF-PQ fleets, object-storage cold tier, query routing across corpora, eval platform" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| HNSW | Low latency, RAM available | Billions on a budget |
| IVF-PQ / DiskANN | Billions, memory-bound | Tiny corpora (complexity) |
| Reranker | Quality matters (almost always) | Ultra-low-latency autocomplete |
| GraphRAG | Multi-hop, entity-centric corpora | Simple FAQ lookup (cost) |
:::

## Failure modes
Chunk boundaries split the answer; filters remove all candidates; prompt injection from retrieved docs; stale index; semantic cache leaking across users; no eval set so regressions go unnoticed.

## Interview angle
- **IC:** walk the pipeline with numbers (latency: embed 10–30 ms, ANN 5–50 ms, rerank 50–200 ms, LLM 0.5–5 s).
- **Architect:** tenancy, ACLs, freshness, eval-gated deploys.
- **Director:** cost per answer, build vs buy (managed RAG vs custom), quality metrics tied to business KPIs.

## Check yourself
:::quiz
```yaml
- q: "Users search for exact error codes like 'E-4031' and semantic retrieval misses them. Fix?"
  options: ["Bigger embedding model", "Add BM25/keyword retrieval in a hybrid setup", "More chunk overlap", "Lower temperature"]
  answer: 1
  why: "Lexical retrieval handles exact tokens that dense embeddings blur."
```
:::

## Sources
See frontmatter.
