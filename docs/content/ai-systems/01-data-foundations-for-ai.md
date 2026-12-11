---
title: Data foundations for AI — making your data usable by models and agents
slug: data-for-ai
track: ai-systems
order: 1
level: advanced
minutes: 60
summary: Unstructured ingestion, document parsing, chunking, embeddings pipelines, feature stores, the lakehouse as AI substrate, permissions-aware data, lineage, and the convergence of OLTP, lakehouse and vector storage.
prerequisites: [system-design/streaming, system-design/lakehouse]
visuals: [rag-pipeline]
tags: [embeddings, feature-store, lakehouse, governance, unstructured]
sources:
  - { title: "Amazon S3 Vectors GA", url: "https://aws.amazon.com/blogs/aws/amazon-s3-vectors-now-generally-available-with-increased-scale-and-performance/", year: 2025 }
  - { title: "Databricks Lakebase (Neon acquisition)", url: "https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems", year: 2025 }
updated: 2026-12-11
---

## Learning goals
- Design an ingestion pipeline for PDFs, HTML, email, tickets, code, audio/video into model-ready form.
- Run embedding generation as a versioned, incremental data pipeline.
- Keep permissions, PII and lineage intact from source to prompt.
- Decide where vectors live (in the OLTP DB, a vector DB, the lakehouse, or object storage).

## Intuition
Your company already has the data. Models can only use what you can **find, trust and are allowed to show**. That makes "AI readiness" mostly a data-engineering problem: parsing, metadata, freshness, access control and evaluation.

## Mechanics
### 1. Data classes
| Class | Examples | AI use |
|---|---|---|
| Structured operational | orders, users, tickets | tools/SQL for agents; features |
| Semi-structured events | clickstream, logs | features, behaviour summaries |
| Unstructured docs | PDFs, wikis, contracts, emails | RAG |
| Media | calls, video, images | transcription/captioning → text + multimodal embeddings |
| Code | repos | code search, agents |

### 2. Ingestion pipeline (batch + incremental)
Connectors (CDC for DBs; webhooks/APIs for SaaS: Drive, Slack, Jira, Notion) → **raw zone** (object storage, immutable) → **parse** (layout-aware PDF parsing, OCR, table extraction; tools: Unstructured, Docling, LlamaParse, Azure Document Intelligence, Textract) → **normalize** (Markdown/JSON with structure) → **enrich** (language, entities, PII tags, ACLs, timestamps, source URI, version) → **chunk** → **embed** → **index**. All steps keyed by `(doc_id, version)` so re-runs are idempotent and only changed docs are reprocessed.

### 3. Embeddings as a data product
- Version the **model + chunking config**; store vectors with `embedding_model_version`. Model upgrade ⇒ backfill job (cost: tokens × corpus) and dual-index during cutover.
- Cost example: 1B chunks × 300 tokens = 300B tokens; at cents per million tokens, a full re-embed is a five-figure-dollar event. Budget it like a reindex.
- Batch on GPUs or provider batch APIs; dedupe identical chunks via content hash.

### 4. Where vectors live
| Option | Pick when |
|---|---|
| **pgvector in your OLTP Postgres** | ≤ tens of millions vectors, need transactional consistency with rows + SQL filters + ACL joins |
| **Dedicated vector DB** (Pinecone, Milvus, Qdrant, Weaviate, Vespa) | 100M–10B vectors, high QPS, advanced filtering/hybrid |
| **Search engine with vectors** (OpenSearch/Elastic/Vespa) | Need BM25 + vectors + facets together |
| **Object-storage-native** (S3 Vectors, LanceDB, Turbopuffer) | Huge, cold-ish corpora; cost dominates; ~100 ms+ acceptable. S3 Vectors GA (Dec 2025) supports up to 2B vectors per index |
| **Lakehouse tables** (embeddings column in Iceberg/Delta/Lance) | Offline analytics, training, batch similarity |

### 5. Feature stores & agent-readable data
Online store (Redis/DynamoDB/Cassandra) + offline store (lakehouse) with point-in-time-correct joins (Feast, Tecton, Databricks/SageMaker/Vertex feature stores). For agents, publish **semantic layers** (metrics definitions, curated views) and **tool APIs** rather than raw tables.

### 6. Permissions-aware AI
- Carry source ACLs as metadata (`allowed_groups`) and **filter at retrieval** (pre-filter in the index), not after generation.
- Row-level security for SQL tools; per-user OAuth tokens for SaaS tools; never a god-mode service account for agents.
- PII detection & redaction at ingest; tenant isolation (namespaces / separate indexes per tenant for enterprise).

### 7. Convergence trend
OLTP + lakehouse + vectors are converging: Databricks turned Neon into **Lakebase** (serverless Postgres alongside the lakehouse, 2025), most databases added vector search, and object storage added native vector query. In practice that means **fewer copies of data, fresher context for agents, and governance applied in one place**.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "10K docs", do: "pgvector + simple chunking; nightly re-ingest" }
- { rung: "10M chunks", do: "Incremental pipeline with CDC/webhooks, versioned embeddings, hybrid search, ACL metadata" }
- { rung: "1B chunks", do: "Dedicated/sharded vector index or object-storage-native tier, GPU batch embedding, tenant namespaces" }
- { rung: "10B+ / PB of docs", do: "Tiered hot/warm/cold vector storage, lakehouse as system of record, re-embed as scheduled program" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| pgvector | Simplicity, transactional joins | > ~50–100M vectors/node with high QPS |
| Managed vector DB | Scale + ops offload | Strict data residency without regional option |
| Object-storage vectors | Cost at billions | Low-latency hot paths |
:::

## Failure modes
Stale embeddings after source edits; ACL drift (doc permissions changed, index not updated); mixed embedding versions in one index; PII leaking into prompts/logs; parsing errors on tables silently degrading answers.

## Interview angle
- **Architect:** source-of-truth vs derived index, freshness SLA, ACL propagation.
- **Director:** data readiness as the gating factor for AI roadmaps; cost of re-embedding.

## Check yourself
:::quiz
```yaml
- q: "Where should document-level permissions be enforced in RAG?"
  options: ["In the prompt", "After generation", "As filters at retrieval time", "Nowhere"]
  answer: 2
  why: "Unauthorized chunks must never reach the model."
```
:::

## Sources
See frontmatter.
