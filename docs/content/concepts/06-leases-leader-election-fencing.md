---
title: Leases, leader election & fencing tokens
slug: leases-fencing
track: concepts
order: 6
level: advanced
minutes: 40
summary: How to guarantee a single active writer, why distributed locks without fencing are unsafe, and what managed services (DynamoDB conditional writes, etcd, Kubernetes Leases, ZooKeeper) give you.
visuals: [fencing-token]
tags: [leases, leader-election, locks, fencing, split-brain]
sources:
  - { title: "How to do distributed locking (Kleppmann)", url: "https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html", year: 2016 }
  - { title: "The Chubby lock service for loosely-coupled distributed systems", url: "https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/", year: 2006 }
  - { title: "Kubernetes Leases", url: "https://kubernetes.io/docs/concepts/architecture/leases/", year: 2026 }
updated: 2026-12-11
---

## Why you're reading this

A cron job runs on 3 replicas "for HA" with a Redis lock. Replica A takes the lock, hits a 40-second GC pause, and the lock expires. Replica B takes it. A wakes up and still thinks it holds the lock, so both write and the nightly payout runs twice. **Locks expire; processes don't know they paused.**

## Where it shows up

Singleton jobs (schedulers, compaction, billing runs), primary election for databases, Kafka partition leadership, shard ownership in stateful services, Kubernetes controllers, stream processor task ownership, agent workflow step ownership.

## Who does it for you

| Option | Status | Notes |
|---|---|---|
| Managed DB failover (RDS/Aurora/Cloud SQL) | 🟢 | Control plane elects and repoints DNS/endpoint |
| Kubernetes `Lease` objects (client-go leaderelection) | 🟡 | Backed by etcd; good for controllers; still needs fencing for external side effects |
| etcd / ZooKeeper / Consul sessions | 🟡 | Ephemeral nodes/leases tied to sessions; revision numbers usable as fencing tokens |
| DynamoDB conditional writes / lock client | 🟡 | `ConditionExpression` with version; lease duration + heartbeats |
| Redis `SET NX PX` / Redlock | ⚠️ | OK for efficiency (avoid duplicate work), **not** for correctness |
| Your own shard-ownership protocol | 🔴 | Leases + epochs + fencing in the storage layer |

## How it works

:::visual{id="fencing-token" caption="Client A pauses past lease expiry; B acquires with token 34; storage rejects A's write with stale token 33."}
:::

1. **Lease** = lock with expiry, renewed by heartbeats. Holder must stop acting before expiry (with a safety margin for clock drift).
2. **Leader election** = everyone tries to acquire the lease; the winner is leader for that **epoch/term**.
3. **Fencing token** = a monotonically increasing number issued with each grant (etcd revision, ZK zxid, DB version). The **resource being protected** rejects writes with a token lower than the highest it has seen.
4. Without step 3, leases only reduce the chance of two writers; with it, safety is enforced at the data.

Related: **STONITH** ("shoot the other node in the head") in classic HA; **epoch numbers** in Kafka (leader epoch) and Raft terms; **generation ids** in consumer groups.

## When you must build it yourself

Any time the protected resource is **outside** the lock service (S3 object, external API, file in a shared store): you must thread the fencing token into that write path, or make the operation idempotent (see 11). Stateful sharded services (WebSocket owners, actor shards, GPU session owners) need epoch-based ownership in the routing table.

## Where the cloud falls short

Managed services elect leaders *for themselves*. Your application's singletons, sharded workers and cross-service locks are yours. Cloud locks via Redis/DynamoDB give mutual exclusion "most of the time"; correctness needs fencing or idempotency.

## How the giants did it

Google **Chubby** (Paxos-backed locks with sequencers: the original fencing tokens) coordinates GFS/Bigtable masters; Kafka uses controller epochs and leader epochs to reject zombie leaders; HDFS NameNode HA uses ZooKeeper + fencing of the old active.

## AI & agentic angle

- **Durable agent workers**: each workflow task is leased to one worker; a zombie worker (paused while waiting on a slow LLM call) must not commit results after its lease is gone. Use task tokens/attempt numbers checked on completion (Temporal and Step Functions do this).
- **Training jobs**: one rank 0 writes the checkpoint manifest; an elastic restart creates a new generation; stale ranks must be fenced from writing.
- **Tool side effects**: send `fencing_token`/`attempt_id` with tool calls so downstream systems can reject stale attempts.

## Failure modes

Lease shorter than GC/network pauses; clock drift making the holder think it has time left; Redis failover losing a lock; no fencing on the storage side; "leader" doing work after losing a network partition.

## Interview angle

"How do you ensure only one instance runs the billing job?" → lease + fencing token checked by the ledger write (or idempotent payout ids), not "Redis lock".

## Check yourself

:::quiz
```yaml
- q: "Where must a fencing token be checked to be effective?"
  options: ["In the lock service", "In the client", "In the resource being written", "In DNS"]
  answer: 2
  why: "Only the protected resource can reject a stale writer."
```
:::

## Connections

Prerequisites: Concepts 02, 04. Used in: Concepts 11, 16; SD 08 consumers; AI 03 durable execution.

## Sources

See frontmatter.
