---
title: Time, clocks & ordering — Lamport, vector clocks, HLC, TrueTime
slug: clocks-ordering
track: concepts
order: 4
level: advanced
minutes: 50
summary: Physical clocks drift and jump, so distributed systems order events with logical, hybrid or bounded-uncertainty clocks. Cloud time services, Spanner's TrueTime, and why LWW conflict resolution quietly loses data.
visuals: [clock-skew, vector-clock-sim]
tags: [clocks, ordering, lamport, vector-clocks, hlc, truetime]
sources:
  - { title: "Time, Clocks, and the Ordering of Events in a Distributed System (Lamport)", url: "https://lamport.azurewebsites.net/pubs/time-clocks.pdf", year: 1978 }
  - { title: "Logical Physical Clocks (HLC, Kulkarni et al.)", url: "https://cse.buffalo.edu/tech-reports/2014-04.pdf", year: 2014 }
  - { title: "Spanner: TrueTime and external consistency", url: "https://research.google/pubs/spanner-googles-globally-distributed-database-2/", year: 2012 }
  - { title: "Amazon Time Sync Service microsecond-accurate time", url: "https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances/", year: 2023 }
updated: 2026-12-11
---

## Why you're reading this

User edits a document in Mumbai at 10:00:00.120 and in Frankfurt at 10:00:00.100, but Frankfurt's clock is 50 ms fast. With "latest timestamp wins", the earlier edit overwrites the later one. You can't sort events across machines by wall-clock time unless you **bound the error**, and the bound determines what you can safely do.

## Where it shows up

Conflict resolution (LWW in DynamoDB global tables MREC, Cassandra), MVCC timestamps (Spanner, CockroachDB, YugabyteDB), event-time processing in streams (watermarks), distributed tracing, idempotency windows, lease expiry, snapshot reads, audit logs, ID generation (Snowflake ids embed time).

## Who does it for you

| Where | Status | Behind the scenes |
|---|---|---|
| AWS Time Sync / GCP & Azure NTP | 🟢 | Satellite + atomic reference clocks; AWS offers microsecond-accurate PTP-based time on supported instances with **ClockBound** to expose error bounds |
| Spanner | 🟢 | **TrueTime** API returns an interval [earliest, latest]; commit waits out the uncertainty (≈ few ms) for external consistency |
| CockroachDB / YugabyteDB | 🟢/🟡 | **Hybrid logical clocks** + max clock offset (default 500 ms) → uncertainty restarts; nodes self-terminate if offset exceeds limit |
| DynamoDB global tables (MREC), Cassandra | 🟡 | Last-writer-wins by timestamp: you accept possible silent loss or design around it |
| Your services | 🟠 | Use monotonic clocks for durations, HLC/UUIDv7/Snowflake ids for ordering, version numbers for concurrency |

## How it works

:::visual{id="clock-skew" caption="Two nodes with drifting clocks; LWW picks the wrong winner. Switch to HLC or version vectors."}
:::

- **Physical clocks**: quartz drift ~10–100 ppm (up to ~8 s/day). NTP corrects to ms-level; leap smearing; clocks can **jump backwards**.
- **Lamport clocks**: counter `L = max(local, received) + 1`. If a → b then L(a) < L(b) (the converse doesn't hold). Gives a total order consistent with causality, but can't detect concurrency.
- **Vector clocks / version vectors**: one counter per node; compare element-wise to detect **concurrent** writes (siblings). Size grows with writers (dotted version vectors trim this).

:::visual{id="vector-clock-sim" caption="Three replicas exchange writes; see which versions dominate and which are concurrent siblings."}
:::

- **Hybrid Logical Clocks (HLC)**: (physical time, logical counter), close to wall time, monotonic, captures causality. Needs a max skew assumption.
- **TrueTime**: bounded uncertainty ε from GPS + atomic clocks in each data center. Spanner assigns commit timestamp s and **waits until s < TT.now().earliest** before releasing locks, so any later transaction anywhere gets a bigger timestamp.

## When you must build it yourself

- Multi-writer replication with **custom merge** (collaborative apps, offline-first mobile): version vectors or CRDTs (see 08).
- Event-time stream processing: **watermark** policy, late-data handling.
- Globally ordered IDs at very high rate without a central sequencer: Snowflake-style (timestamp | worker id | sequence), with clock-rollback protection.
- Leases and fencing (see 06): never trust wall-clock expiry alone.

## Where the cloud falls short

- Managed multi-region KV defaults to **LWW**, which is simple but lossy under concurrent writes.
- Tight time bounds (ClockBound/PTP) exist on specific instance types/regions; serverless and containers may not expose them.
- Cross-cloud: no shared TrueTime-like guarantee.

## How the giants did it

- **Google**: TrueTime hardware in every data center; enables Spanner's external consistency.
- **Amazon**: invested in microsecond-accurate time for EC2 plus ClockBound. Aurora DSQL relies on precise time to coordinate commits across regions with low latency.
- **Twitter Snowflake / Discord / Instagram**: time-ordered 64-bit ids generated per worker.
- **CockroachDB**: HLC + uncertainty intervals; documented as the way to get near-Spanner semantics without atomic clocks.

## AI & agentic angle

- **Agent traces**: steps from many tools/services need a causal order for debugging and replay. Use trace/span ids plus HLC timestamps, not raw `Date.now()` from each container.
- **Multi-agent shared memory**: two agents update the same fact concurrently. LWW silently drops one. Use version vectors to surface conflicts or CRDT structures (see 08).
- **Event-time features for ML** (fraud, recommendations): point-in-time correctness in feature stores relies on consistent event time and watermarks, or you train on the future (label leakage).

## Failure modes

Clock jump backwards producing duplicate Snowflake ids; LWW across regions dropping writes; lease held past expiry due to a GC pause; out-of-order events breaking "latest status" logic.

## Interview angle

- Say "I won't rely on wall clocks for ordering across nodes" and name the alternative (version numbers, HLC, consensus log).
- Explain Spanner commit-wait in two sentences.

## Check yourself

:::quiz
```yaml
- q: "What can vector clocks detect that Lamport clocks cannot?"
  options: ["Message loss", "Concurrent (causally unrelated) updates", "Clock drift", "Leader failure"]
  answer: 1
  why: "Element-wise comparison shows neither version dominates."
- q: "Spanner's commit-wait exists to…"
  options: ["Batch writes", "Ensure timestamps respect real-time order despite clock uncertainty", "Reduce fsyncs", "Throttle clients"]
  answer: 1
  why: "Waiting out ε guarantees later transactions see higher timestamps."
```
:::

## Connections

Used in: Concepts 02, 05, 06, 08; SD 06 multi-region; SD 08 streaming (watermarks); AI 03 agents.

## Sources

See frontmatter.
