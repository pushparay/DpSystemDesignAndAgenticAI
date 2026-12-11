---
title: Distributed systems concepts — what they are, who does them for you, and when you must build them
slug: index
track: concepts
order: 0
level: foundation
minutes: 15
summary: The primitives under every large system (consistent hashing, consensus, quorums, clocks, transactions, leases, gossip, CRDTs, erasure coding, sketches, idempotency, load balancing, admission control, Merkle trees, metadata services, cells), each explained end to end with its cloud and AI context.
tags: [index, concepts, distributed-systems]
updated: 2026-12-11
---

# Concepts track

## Why this track exists

The System Design track shows **architectures**. This track explains the **mechanisms inside them**. You meet them in interviews as "how would you replicate across regions?", "how do you pick a leader?" or "how do you avoid double-charging?". You also meet them as a founder, when the cloud stops doing it for you.

Each concept page answers six questions:

1. **Why does this exist?** The concrete problem, as a short story.
2. **Who does it for you today?** Which managed service runs it behind the scenes on AWS, GCP and Azure.
3. **How does it work?** The mechanics step by step, with an animated visual.
4. **When must you build or tune it yourself?** The scale or conditions where the cloud stops helping, often at petabyte scale or in multi-region setups.
5. **How did the giants do it?** Google, Meta, Microsoft, Amazon, Netflix, LinkedIn, Uber and others.
6. **Where does it show up in AI and agentic systems?** The same idea applied to GPUs, KV caches, agents, memory and RAG.

## The responsibility ladder (used on every page)

| Level | Meaning | Example |
|---|---|---|
| 🟢 **Managed** | The cloud does it invisibly. You never see it. | DynamoDB's internal Paxos replication; S3's erasure coding |
| 🟡 **Configure** | The cloud offers it; you choose settings and own the consequences | Aurora Global Database failover, DynamoDB global tables consistency mode, Kafka acks |
| 🟠 **Assemble** | You combine managed pieces and write the glue | Outbox + Debezium + MSK; idempotency keys in your API; cell router |
| 🔴 **Build** | You implement the mechanism yourself because no service fits your scale, cost or semantics | Figma's DBProxy, LinkedIn's Northguard, Meta's Tectonic, Uber's Docstore |

**Rule of thumb:** most companies live in 🟢/🟡 below ~1 PB and ~10M users. They move into 🟠 for correctness across services (idempotency, sagas, CDC) at any scale. They reach 🔴 when one of these is true:
- **unit cost** at PB–EB scale (managed margins × your volume exceed a team's salary several times over),
- **semantics** the cloud doesn't offer (e.g. cross-service transactions, custom conflict resolution, tenant-aware placement),
- **blast radius / independence** (you can't accept a provider's regional control plane as a single point of failure),
- **performance** (tail latency, hardware-specific tuning, GPUs).

## Concept map

```mermaid
flowchart LR
  CH[01 Consistent hashing] --> LB[12 Load balancing & routing]
  CH --> Q[03 Quorums & replication]
  CON[02 Consensus] --> LE[06 Leases, leader election, fencing]
  CON --> TX[05 Distributed transactions]
  CON --> META[15 Metadata at scale]
  CLK[04 Clocks & ordering] --> TX
  CLK --> CRDT[08 CRDTs & conflicts]
  Q --> MERK[14 Merkle trees & anti-entropy]
  GOS[07 Membership & gossip] --> Q
  GOS --> LB
  EC[09 Erasure coding & durability] --> META
  SK[10 Bloom filters & sketches] --> Q
  ID[11 Idempotency & exactly-once] --> TX
  AC[13 Admission control & backpressure] --> CELL[16 Cells & static stability]
  LB --> CELL
  META --> CELL
```

## Pages

| # | Concept | One-line why |
|---|---|---|
| 01 | Consistent hashing | Add or remove servers without reshuffling everything |
| 02 | Consensus (Paxos, Raft) | Many machines agree on one value or log despite failures |
| 03 | Quorums & replication protocols | Decide how many copies must answer before you trust a read or write |
| 04 | Time, clocks & ordering | Know what happened first when clocks lie |
| 05 | Distributed transactions | Change data in several places atomically, or compensate |
| 06 | Leases, leader election & fencing | One writer at a time, even after a pause or partition |
| 07 | Membership, gossip & failure detection | Know who is alive in a fleet of 10,000 nodes |
| 08 | CRDTs & conflict resolution | Let replicas accept writes independently and still converge |
| 09 | Erasure coding & durability | Keep 11 nines of durability without storing 3 full copies of an exabyte |
| 10 | Bloom filters & sketches | Answer "have I seen this / how many / which are top" in tiny memory |
| 11 | Idempotency & exactly-once | Retries are inevitable; duplicate effects must not be |
| 12 | Load balancing & routing | Spread work evenly while keeping affinity where it matters |
| 13 | Admission control, backpressure & rate limiting | Stay up when demand exceeds capacity |
| 14 | Merkle trees & anti-entropy | Find which of a billion records differ between two replicas cheaply |
| 15 | Metadata at scale | The real bottleneck of every exabyte system |
| 16 | Cells, control planes & static stability | Limit blast radius; survive when the control plane is down |

Continue with: System Design **17 Where the cloud stops**, **18 Hyperscaler internals**, **19 Capstone: zettabyte-scale agentic data platform**, and AI Systems **06 Distributed primitives in AI systems**.
