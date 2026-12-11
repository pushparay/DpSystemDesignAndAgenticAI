---
title: CRDTs & conflict resolution — when replicas accept writes independently
slug: crdts
track: concepts
order: 8
level: principal
minutes: 50
summary: LWW, version vectors with app merges, and conflict-free replicated data types (counters, sets, registers, sequences). What DynamoDB/Cosmos DB/Cassandra do by default, and how Figma-style multiplayer and multi-agent shared memory need more.
visuals: [crdt-merge, lww-loss]
tags: [crdt, conflict-resolution, multi-master, collaboration, offline-first]
sources:
  - { title: "Conflict-free Replicated Data Types (Shapiro et al.)", url: "https://hal.inria.fr/inria-00609399/document", year: 2011 }
  - { title: "How Figma's multiplayer technology works", url: "https://www.figma.com/blog/how-figmas-multiplayer-technology-works/", year: 2019 }
  - { title: "Azure Cosmos DB conflict resolution policies", url: "https://learn.microsoft.com/en-us/azure/cosmos-db/conflict-resolution-policies", year: 2026 }
  - { title: "DynamoDB global tables how it works", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html", year: 2026 }
updated: 2026-12-11
---

## Why you're reading this

Active-active across regions means two regions can update the same item at the same moment. Something has to decide the result. Most managed services decide with **last-writer-wins**, so one of two concurrent cart additions just disappears. CRDTs are data types designed so concurrent updates **merge deterministically without losing intent**.

## Where it shows up

Multi-region multi-writer databases, collaborative editors (docs, design tools, whiteboards), offline-first mobile sync, counters (likes, views), presence, shopping carts, distributed caches, **shared memory between agents**.

## Who does it for you

| Service | Status | Default behaviour |
|---|---|---|
| DynamoDB global tables (MREC) | 🟡 | LWW by timestamp; replication usually 1–2 s |
| DynamoDB global tables (MRSC) | 🟢 | No conflicts (strong consistency); higher write latency |
| Cosmos DB multi-region writes | 🟡 | LWW on a path (default `_ts`) or **custom stored-procedure merge** or conflict feed |
| Cassandra/Scylla | 🟡 | Cell-level LWW; counters are a special CRDT-like type |
| Redis Enterprise Active-Active | 🟢 | CRDT-based data types (counters, sets, strings) |
| Riak | 🟢 | Built-in CRDTs (maps, sets, counters, flags) |
| Collaborative apps | 🔴/🟠 | Yjs, Automerge, Liveblocks, or your own server-authoritative model |

## How it works

:::visual{id="lww-loss" caption="Two regions add different items to the same cart; LWW keeps one. Switch to OR-Set; both survive."}
:::

A CRDT is state (or operations) plus a **merge** that is commutative, associative and idempotent. Replicas can then exchange states in any order, any number of times, and converge.

| Type | Semantics | Use |
|---|---|---|
| **G-Counter** | per-replica counters; value = sum; merge = element-wise max | views, likes |
| **PN-Counter** | two G-Counters (inc, dec) | stock deltas (with care) |
| **LWW-Register** | value + timestamp; highest wins | profile field where loss is OK |
| **MV-Register** | keep concurrent values as siblings | let app/user choose |
| **G-Set / 2P-Set / OR-Set** | add-only / add-remove once / observed-remove (add wins) | tags, carts, membership |
| **LWW-Map / OR-Map** | maps of CRDTs | documents |
| **RGA / Logoot / Fugue / YATA (Yjs)** | sequences for text | collaborative text |

:::visual{id="crdt-merge" caption="Three replicas apply ops offline; reconnect in random order; states converge."}
:::

Other approaches:
- **Operational Transformation (OT)**: central server transforms concurrent ops (Google Docs lineage).
- **Server-authoritative last-write per property**: Figma's multiplayer uses a central server per document and resolves conflicts per property, keeping things simple because it isn't fully peer-to-peer.
- **Avoid conflicts**: single home region per entity (see SD 06). This is usually the best answer for business data.

### What CRDTs can't do
Global invariants: "balance ≥ 0", "only 100 tickets", "unique username". Use consensus or escrow (pre-allocated quotas per region) for those.

## When you must build it yourself

Collaborative products, offline-first apps, multi-region active-active with app-specific merges, edge/IoT sync. Also at PB scale, when cross-region strong consistency costs too much for high-volume commutative data (counters, presence, telemetry aggregates).

## Where the cloud falls short

Defaults are LWW, which is lossy for anything but idempotent overwrites. Custom merge exists (Cosmos DB) but logic and testing are yours. Strong multi-region modes avoid conflicts at the cost of latency.

## How the giants did it

Amazon's Dynamo shopping cart (siblings merged by app: "add" wins), Riak CRDTs at gaming/telecom companies, Redis Active-Active, SoundCloud's Roshi (LWW-sets for timelines), Figma (server-authoritative per-property LWW + fractional indexing for order), Apple Notes and many offline-first apps using CRDT libraries.

## AI & agentic angle

- **Shared agent memory/blackboard**: several agents write findings concurrently. Model it as an OR-Set of facts with provenance, plus LWW-registers per "slot" where overwrite is fine. Don't let two agents overwrite a single text blob.
- **Collaborative AI editors** (human + AI editing one document): the AI's edits are just more ops in the same CRDT/OT stream, which keeps them mergeable, attributable and undoable.
- **Edge/on-device agents** syncing state later: CRDTs avoid a "who wins" fight when reconnecting.
- **Counters for token/cost budgets across regions**: PN-counters give approximate global usage; enforce hard caps with per-region escrow.

## Failure modes

LWW with skewed clocks; tombstones never garbage-collected (state grows forever); using CRDT counters to enforce limits; merging semantically incompatible edits that are "convergent but wrong" (both edits survive but the paragraph makes no sense).

## Interview angle

"Active-active: what happens on concurrent writes?" → classify data: avoid (home region), merge (CRDT), accept loss (LWW), or prevent (consensus/escrow).

## Check yourself

:::quiz
```yaml
- q: "Which property must a CRDT merge function have?"
  options: ["Only commutative", "Commutative, associative and idempotent", "Must use timestamps", "Must be coordinated"]
  answer: 1
  why: "So any order/duplication of exchanges converges to the same state."
- q: "Can a PN-counter CRDT enforce 'inventory never below zero' across regions?"
  options: ["Yes", "No — invariants need coordination or escrow", "Only with LWW", "Only with vector clocks"]
  answer: 1
  why: "Concurrent decrements can each pass local checks and jointly overshoot."
```
:::

## Connections

Prerequisites: Concepts 04. Used in: SD 06, Problem bank #11, #15, #42; AI 03 memory.

## Sources

See frontmatter.
