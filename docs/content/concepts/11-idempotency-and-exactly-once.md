---
title: Idempotency & exactly-once — making retries safe everywhere
slug: idempotency
track: concepts
order: 11
level: intermediate
minutes: 40
summary: Networks force retries; retries create duplicates. Idempotency keys, dedup tables, conditional writes, Kafka idempotent producers and transactions, and why "exactly-once" is always end-to-end design, never a checkbox.
visuals: [exactly-once, idempotency-key-flow]
tags: [idempotency, exactly-once, retries, dedup, kafka]
sources:
  - { title: "Designing robust and predictable APIs with idempotency (Stripe)", url: "https://stripe.com/blog/idempotency", year: 2017 }
  - { title: "Making retries safe with idempotent APIs (Amazon Builders' Library)", url: "https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/", year: 2021 }
  - { title: "Kafka exactly-once semantics (KIP-98)", url: "https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging", year: 2017 }
  - { title: "Introducing Netflix's Key-Value Data Abstraction Layer", url: "https://netflixtechblog.com/introducing-netflixs-key-value-data-abstraction-layer-1ea8a0a11b30", year: 2024 }
updated: 2026-12-11
---

## Why you're reading this

The client sends "charge ₹5,000". The server charges and then times out before replying. The client retries, and the user is charged twice. The **Two Generals problem** means the client can never know for sure whether the first request succeeded. So the system must be built so that **doing the operation twice has the same effect as doing it once**.

## Where it shows up

Every API with retries (all of them), queue consumers (at-least-once delivery), webhooks, payments, stream processing, ETL backfills, CDC consumers, **agent tool calls** (LLM runtimes retry on errors).

## Who does it for you

| Where | Status | What it covers |
|---|---|---|
| SQS FIFO dedup id (5-min window), SNS FIFO | 🟢/🟡 | Dedup **within the queue only** |
| Kafka idempotent producer (PID + sequence) | 🟢 default in modern clients | Duplicate writes from producer retries |
| Kafka transactions (read-process-write) | 🟡 | Exactly-once **within Kafka** |
| Flink checkpoints + two-phase-commit sinks | 🟡 | End-to-end for supported sinks |
| DynamoDB `ClientRequestToken` on transactions, conditional writes | 🟡 | Idempotent transactional writes (10-min window) |
| Stripe/PSP idempotency keys | 🟡 | Payment API side |
| Step Functions / Temporal activity semantics | 🟡 | Workflow history dedups *completed* steps; activities themselves must be idempotent |
| **Your APIs, consumers, side effects** | 🟠 | Everything else |

## How it works

:::visual{id="idempotency-key-flow" caption="Client sends Idempotency-Key; server stores key → (status, response); retry returns stored response; concurrent duplicate waits or gets 409."}
:::

**Idempotency key pattern (APIs):**
1. Client generates a unique key per logical operation (UUIDv7) and sends it on every retry.
2. Server, in one transaction: insert `(key, request_hash, status=IN_PROGRESS)`. If the key already exists: same hash + completed → return the stored response; in progress → 409/wait; different hash → 422.
3. Perform the operation, store the response, and mark it COMPLETED.
4. Expire keys after a window longer than the client retry horizon (24 h typical).

**Natural idempotency:** `PUT /users/42 {…}` (set state), upsert by business key, `INSERT … ON CONFLICT DO NOTHING`, conditional writes (`version = n`), set semantics.

**Consumer dedup:** keep a processed-ids table (or Bloom-filter prefilter + table) keyed by event id within the retention window; do the dedup insert **in the same transaction** as the side effect's DB write.

:::visual{id="exactly-once" caption="Producer retries → idempotent producer → transactional read-process-write → idempotent sink."}
:::

**Exactly-once = at-least-once delivery + idempotent processing + atomic state/offset commit.** Any external side effect (email, payment, webhook) breaks the chain unless that system accepts your idempotency key.

## When you must build it yourself

Always, at API and consumer boundaries. At large scale, dedup state itself becomes big: a 24 h window at 1M req/s is 86B keys. Partition the dedup store by key, use TTL, and use Bloom filters to skip most lookups.

## Where the cloud falls short

Each service dedups only within itself and within short windows (SQS FIFO 5 min, DynamoDB tokens 10 min). Cross-service, cross-region (replays after failover), and long backfills are yours. Regional failover can **replay** in-flight requests in the other region; only idempotency keys stored in a replicated store protect you.

## How the giants did it

Stripe's idempotency keys are a public API contract; Amazon's internal guidance requires idempotent APIs with client tokens; Netflix's KV abstraction has clients generate an idempotency token per mutation; Uber's ledgers are immutable and append-only with unique transaction ids.

## AI & agentic angle

- **Tool calls must carry idempotency keys** derived from (run_id, step_id, attempt-independent intent). Then if the runtime or LLM retries after a timeout, "send invoice" doesn't send two invoices.
- **The model may call the same tool twice** in one plan (hallucinated repetition). Dedup on semantic intent hash + time window for dangerous tools, and require confirmation for non-idempotent ones.
- **Durable execution** records completed activities so replay skips them, but an activity that crashed mid-way will be retried. Make the activity idempotent.
- **Embedding/indexing pipelines**: upsert by (doc_id, chunk_id, version) so re-runs and backfills don't duplicate vectors.

## Failure modes

Key generated per attempt instead of per operation; key stored after the side effect (crash in between → duplicate); dedup window shorter than retry/backfill horizon; ignoring request-body mismatch for the same key.

## Interview angle

Payments, ordering, notifications: say "idempotency key" in the first 5 minutes and explain storage, window and concurrency handling.

## Check yourself

:::quiz
```yaml
- q: "Kafka transactions give exactly-once for…"
  options: ["Emails sent by consumers", "Read-process-write within Kafka (and transactional sinks)", "Any external API", "Cross-region replication"]
  answer: 1
  why: "External side effects need their own idempotency."
```
:::

## Connections

Used in: Concepts 05, 06, 13; SD 08, SD 11; Problem bank #6, #20, #23, #27, #41; AI 03.

## Sources

See frontmatter.
