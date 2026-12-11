---
title: Consensus — Paxos, Raft, and why everything strong is built on them
slug: consensus
track: concepts
order: 2
level: principal
minutes: 70
summary: How a group of machines agrees on one ordered log despite crashes and partitions. Where AWS, Google and Azure run consensus for you, what it costs across regions, and when you run your own.
visuals: [raft-election, multi-paxos-log, consensus-latency-map]
tags: [consensus, raft, paxos, replication, linearizability]
sources:
  - { title: "Paxos Made Simple (Lamport)", url: "https://lamport.azurewebsites.net/pubs/paxos-simple.pdf", year: 2001 }
  - { title: "In Search of an Understandable Consensus Algorithm (Raft)", url: "https://raft.github.io/raft.pdf", year: 2014 }
  - { title: "Spanner: Google's Globally-Distributed Database (OSDI)", url: "https://research.google/pubs/spanner-googles-globally-distributed-database-2/", year: 2012 }
  - { title: "Amazon DynamoDB (USENIX ATC)", url: "https://www.usenix.org/conference/atc22/presentation/elhemali", year: 2022 }
  - { title: "DynamoDB global tables multi-Region strong consistency GA", url: "https://aws.amazon.com/about-aws/whats-new/2025/06/amazon-dynamo-db-global-tables-multi-region-strong-consistency-generally-available", year: 2025 }
  - { title: "LinkedIn Northguard and Xinfra (InfoQ)", url: "https://www.infoq.com/news/2025/06/linkedin-northguard-xinfra", year: 2025 }
updated: 2026-12-11
---

## Why you're reading this

Two servers both think they're the primary and both accept a payment: that's **split brain**, and money is lost. Any time you need **exactly one answer** (who is leader, what's the next log entry, does this username exist, is this lock held), you need consensus or a service built on it.

## Where it shows up

Leader election (Kafka KRaft controller, Kubernetes via etcd), replicated logs (every Raft/Paxos database: Spanner, CockroachDB, TiKV, YugabyteDB, etcd, Consul, ZooKeeper's ZAB), metadata services (Colossus curators sit on Bigtable, which uses Chubby/Paxos; LinkedIn Northguard spreads metadata over many Raft groups), DynamoDB partitions (Multi-Paxos per partition), distributed locks, configuration, and **globally consistent commits** (Spanner, Aurora DSQL, DynamoDB MRSC).

## Who does it for you

| Where | Status | Behind the scenes |
|---|---|---|
| DynamoDB (single region) | 🟢 | Each partition is a Multi-Paxos group of 3 replicas across AZs; leader serves strongly consistent reads |
| Aurora (single region) | 🟢 | Quorum writes 4/6 copies across 3 AZs (quorum, not full consensus; the single writer is chosen by the control plane) |
| Spanner, Aurora DSQL, CockroachDB Cloud, Cosmos DB strong | 🟢 | Paxos/Raft per split/range, plus cross-region commit coordination |
| DynamoDB global tables **MRSC** (GA June 2025) | 🟡 | Strongly consistent multi-region with a **witness** region; you accept higher write latency and some feature limits (e.g. no TTL) |
| EKS/GKE/AKS control plane | 🟢 | Managed etcd (Raft) |
| Self-run etcd/ZooKeeper/Consul, Kafka KRaft | 🟡/🔴 | You size, upgrade, back up and monitor quorum health |
| Your own replicated state machine (scheduler, ledger, metadata) | 🔴 | Use a library (etcd/raft, hashicorp/raft, Apache Ratis, openraft); never write Paxos from scratch |

## How it works (Raft)

:::visual{id="raft-election" caption="Kill the leader; watch timeouts, a new term, votes, and log catch-up."}
:::

1. **Terms** number epochs. Each term has at most one leader.
2. Followers expect heartbeats; on timeout (randomized 150–300 ms), one becomes a **candidate**, increments the term, and requests votes. Voters grant one vote per term, only to candidates whose log is at least as up-to-date.
3. **Majority** of votes → leader. Split votes → retry after random timeout.
4. Leader appends client commands to its log, sends `AppendEntries`; an entry is **committed** once stored on a majority; the leader applies it and replies.
5. Logs are repaired by the leader (followers' conflicting suffixes are overwritten).
6. **Safety:** committed entries are never lost because any future majority overlaps the old one.

**Paxos** reaches the same guarantees with proposers/acceptors/learners; **Multi-Paxos** with a stable leader is equivalent in practice. Variants: **EPaxos** (leaderless, commutative commands), **Flexible Paxos** (phase quorums can differ), **Raft with joint consensus** for membership changes, **leader leases** for local reads.

:::visual{id="multi-paxos-log" caption="A replicated log: slots, proposals, accepts, commit index, and apply to the state machine."}
:::

### The cost: latency = distance to a majority

:::visual{id="consensus-latency-map" caption="Place 3 or 5 replicas on a world map; see commit latency from each client region."}
:::

| Placement | Commit latency (approx.) | Survives |
|---|---|---|
| 3 replicas, 3 AZs in one region | 1–3 ms | 1 AZ loss |
| 5 replicas, 3 regions on one continent (2-2-1) | 10–30 ms | 1 region loss |
| 5 replicas, global (US/EU/Asia) | 100–200 ms | 1–2 region losses |
| 2 regions + witness (DynamoDB MRSC / Aurora DSQL style) | ~RTT between the 2 near regions | 1 region loss |

**Read paths:** leader reads (strong, one hop to leader), lease-based local reads (strong if clocks are bounded), follower reads with bounded staleness (cheap).

## When you must build or run it yourself

- Your **own control plane**: job schedulers, tenant→cell maps, shard maps, feature-flag systems that must never disagree.
- **Metadata at EB scale**: Colossus, Tectonic and Northguard all built sharded metadata on top of many consensus groups instead of one big one (see Concepts 15).
- **Multi-cloud or on-prem** strong coordination, where no single provider's managed service spans both.
- **Cost**: a managed globally consistent DB costs a lot at very high write volumes; some teams run CockroachDB/YugabyteDB/TiDB themselves.

## Where the cloud falls short

- **Strong multi-region is opt-in and constrained**: available only in some region sets, with write latency ≥ inter-region RTT and feature limits. DynamoDB MRSC tables, for example, can't use TTL deletion.
- **Consensus inside one service doesn't give consensus across services.** DynamoDB and S3 are each consistent, but a write to both isn't atomic (see 05 Transactions).
- **Control planes are themselves consensus systems with regional dependencies.** When they fail, you can't create, scale or fail over resources even if data planes run (see SD 17, the October 2025 us-east-1 outage).

## How the giants did it

- **Google Chubby** (Paxos lock service) underpins Bigtable/GFS-era coordination; **Spanner** runs a Paxos group per split, plus TrueTime for global ordering.
- **Amazon DynamoDB:** Multi-Paxos per partition, leader leases for strongly consistent reads, automatic re-election in seconds.
- **Meta:** ZooKeeper-like coordination plus their own replicated logs (LogDevice); many internal metadata stores use Raft-like replication.
- **LinkedIn Northguard:** replaced Kafka's centralized controller with metadata sharded across independent Raft-backed state machines ("vnodes") to scale past 150 Kafka clusters handling 32T records/day.

## AI & agentic angle

- **Agent orchestration state:** durable execution engines (Temporal etc.) depend on a consistent history store. Only one worker may "own" a workflow step; that ownership is a lease granted by a consensus-backed store.
- **Distributed training:** the job coordinator (rank assignment, rendezvous, checkpoint manifest commit) needs one truth. PyTorch elastic uses etcd/c10d rendezvous.
- **Multi-agent shared state:** "which agent claimed this task?" needs consensus (or a single-writer queue). LLMs voting is **not** consensus in the distributed-systems sense: it gives no safety under failures.
- **Model/feature registry & rollout flags** must be consistent across regions; a split-brain registry can serve two different model versions to the same tenant.

## Failure modes

Even number of nodes (4 tolerates no more than 3); all replicas in one AZ; disk fsync latency spikes stalling the leader; leader in a far region making every commit slow; membership changes done unsafely; etcd database growth (compaction/defrag forgotten) taking down Kubernetes.

## Interview angle

- **IC:** describe Raft election and commit; why majority.
- **Architect:** placement of replicas vs latency vs survivability; leader-local reads; per-shard groups (multi-Raft) for scale.
- **Director:** buy (Spanner/DSQL/Cockroach Cloud) vs operate; the latency tax of global consistency on product UX.

## Check yourself

:::quiz
```yaml
- q: "Why can a minority partition never commit in Raft?"
  options: ["It lacks a leader certificate", "Commit needs a majority acknowledgment", "Clocks are wrong", "Heartbeats stop"]
  answer: 1
  why: "Majority overlap is what guarantees committed entries survive."
- q: "Five replicas across US, EU and Asia. What dominates commit latency?"
  options: ["Disk fsync", "RTT to the nearest majority", "CPU", "Serialization"]
  answer: 1
  why: "Leader must hear from 2 others; the 2nd-closest replica's RTT sets the floor."
```
:::

## Connections

Prerequisites: Concepts 03 (quorums), 04 (clocks). Used in: SD 06 multi-region, SD 10, Concepts 05, 06, 15, 16; AI 03 agents.

## Sources

See frontmatter.
