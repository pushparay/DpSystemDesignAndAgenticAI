---
title: Distributed transactions — 2PC, Percolator, Calvin, sagas, outbox
slug: distributed-transactions
track: concepts
order: 5
level: principal
minutes: 60
summary: How to change data in several partitions, databases or services atomically, or compensate when you can't. What managed databases give you inside one service, and why everything across services is yours to build.
visuals: [2pc-vs-saga, outbox-relay]
tags: [transactions, 2pc, saga, outbox, percolator, calvin]
sources:
  - { title: "Large-scale Incremental Processing Using Distributed Transactions and Notifications (Percolator)", url: "https://research.google/pubs/large-scale-incremental-processing-using-distributed-transactions-and-notifications/", year: 2010 }
  - { title: "Calvin: Fast Distributed Transactions for Partitioned Database Systems", url: "https://cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf", year: 2012 }
  - { title: "Sagas (Garcia-Molina & Salem)", url: "https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf", year: 1987 }
  - { title: "How LedgerStore supports trillions of indexes (Uber)", url: "https://www.uber.com/blog/how-ledgerstore-supports-trillions-of-indexes/", year: 2024 }
updated: 2026-12-11
---

## Why you're reading this

Checkout must: reserve inventory (Inventory DB), charge the card (Payments service/PSP), create the order (Orders DB) and publish `OrderPlaced` (Kafka). Any step can fail, time out or succeed without telling you. Without a transaction strategy you will oversell, double-charge or lose orders, and you'll find out from customers.

## Where it shows up

Payments and ledgers, inventory/booking, cross-shard updates (user A pays user B on different shards), database + event publish, multi-step agent workflows with real-world side effects.

## Who does it for you

| Scope | Status | Behind the scenes |
|---|---|---|
| One row/partition | 🟢 | Every DB |
| Many rows in one non-distributed DB | 🟢 | ACID (Postgres/MySQL) |
| Many partitions in one distributed DB | 🟢 | Spanner/CockroachDB/Yugabyte/TiDB/Aurora DSQL use 2PC over consensus groups; **DynamoDB TransactWriteItems** (up to 100 items, same region); Cosmos DB transactional batch (same partition key) |
| Across regions in one service | 🟡 | Spanner/DSQL/DynamoDB MRSC (latency cost); MREC global tables do **not** give multi-region transactions |
| **Across services / databases / SaaS APIs** | 🟠/🔴 | Nobody. You assemble sagas, outbox, idempotency, reconciliation |
| Workflow orchestration | 🟡 | Step Functions, Temporal Cloud, Durable Functions, Workflows give durable state machines, but compensations are your code |

## How it works

:::visual{id="2pc-vs-saga" caption="Same checkout: 2PC with a coordinator vs an orchestrated saga with compensations. Fail each step."}
:::

### Two-phase commit (2PC)
1. Coordinator sends **PREPARE**; each participant durably locks/writes intent and votes yes/no.
2. If all yes → **COMMIT**; else **ABORT**.
- Problem: if the coordinator dies after prepare, participants **block** holding locks. Fix: make the coordinator itself replicated (consensus), which is what Spanner and CockroachDB do, so 2PC becomes non-blocking in practice.
- Cost: 2+ round trips; cross-region = 2 × RTT.

### Percolator (Google, on Bigtable)
Client-coordinated 2PC with a **primary lock**; secondary locks point to the primary; a timestamp oracle orders transactions; crashed transactions are cleaned up lazily by readers checking the primary. Used by TiDB/TiKV. Uber LedgerStore's intent-then-commit strongly consistent indexes follow a related pattern: reads resolve dangling intents.

### Deterministic (Calvin / FaunaDB-style)
Sequence transactions first (consensus on the order), then every replica executes deterministically, so no 2PC is needed. This requires knowing read/write sets up front.

### Sagas
A sequence of local transactions T1..Tn with compensations C1..Cn-1. On failure at Tk, run Ck-1..C1.
- **Orchestration**: a central workflow (Temporal/Step Functions) calls steps and compensations. Easier to reason about.
- **Choreography**: services react to events. Looser, but harder to trace.
- Sagas give **ACD without I**: intermediate states are visible, so use semantic locks (status = PENDING), commutative updates, and reservations with TTLs.

### Transactional outbox

:::visual{id="outbox-relay" caption="Write state + outbox row in one DB transaction; relay publishes; consumer dedups."}
:::

Solves "update DB and publish event" atomically: insert the event in an `outbox` table inside the same local transaction; a relay (Debezium/poller) publishes; consumers dedup by event id (see 11).

## When you must build it yourself

Always across services. In particular:
- **Payments**: PSP calls aren't transactional, so you need idempotency keys + state machine + reconciliation jobs against PSP reports.
- **Booking/inventory**: reservations with expiry (hold → confirm → release).
- **Cross-shard money movement** in a sharded RDBMS without distributed transactions: double-entry ledger rows written via saga with an idempotent transfer id; balances derived.
- **Agentic tool chains** that touch external systems.

## Where the cloud falls short

- Managed transactions stop at the **service boundary** (DynamoDB ↔ S3 ↔ SQS are not one transaction).
- Even DynamoDB transactions are region-local and size-limited; Cosmos DB batch is per logical partition.
- Workflow services give durability, **not** correctness of compensations.

## How the giants did it

- **Google**: Spanner (2PC over Paxos + TrueTime); Percolator for incremental indexing of the web.
- **Uber**: ledger-based money movement; LedgerStore strongly consistent indexes only where needed; eventual elsewhere.
- **Stripe**: idempotency keys on every mutating API; internal state machines; reconciliation.
- **Amazon retail**: famously embraced eventual consistency plus apologies/compensation (the Dynamo shopping cart merges).

## AI & agentic angle

- An agent that "books a flight, then a hotel, then charges the card" is a **saga**. Every tool needs an idempotency key, a compensating tool (cancel booking), and a recorded state so a crashed run resumes instead of redoing steps.
- **Human approval** steps are saga pauses with timeouts.
- **Never let the LLM decide whether a step already happened.** That must come from the durable workflow history.
- **Multi-agent task claiming**: use a single-writer queue or conditional writes (`attribute_not_exists`, `SELECT … FOR UPDATE SKIP LOCKED`) so two agents can't claim one task.

## Failure modes

Compensation that can't compensate (email already sent → send a correction); missing timeouts leaving reservations forever; dual-write without outbox; 2PC coordinator SPOF; sagas without idempotency re-executing charges on retry.

## Interview angle

- Map each step: local txn? external side effect? compensation? idempotency key? timeout?
- Explain why you'd pick distributed SQL (one service, strong invariants) vs saga (many services).

## Check yourself

:::quiz
```yaml
- q: "Sagas sacrifice which ACID property?"
  options: ["Atomicity", "Consistency", "Isolation", "Durability"]
  answer: 2
  why: "Intermediate states are visible; atomicity is approximated by compensation."
- q: "Why do Spanner/CockroachDB avoid 2PC's blocking problem?"
  options: ["They skip prepare", "The coordinator's state is itself replicated by consensus", "They use LWW", "They use sagas"]
  answer: 1
  why: "A replicated coordinator can't be lost by a single crash."
```
:::

## Connections

Prerequisites: Concepts 02, 04, 11. Used in: SD 05 cross-shard, SD 08 outbox, Problem bank #18–20, #23–24; AI 03 durable agents.

## Sources

See frontmatter.
