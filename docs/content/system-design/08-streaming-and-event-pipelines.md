---
title: Streaming & event pipelines — from a queue to trillions of events per day
slug: streaming
track: system-design
order: 8
level: advanced
minutes: 90
summary: Queues vs logs, Kafka internals, partitions and ordering, consumer groups, delivery semantics and exactly-once, CDC and the outbox pattern, stream processing with state, backfills, tiered storage, and multi-region streaming.
prerequisites: [foundations, sharding]
visuals: [kafka-partitions, exactly-once, cdc-flow, backpressure]
tags: [kafka, streaming, cdc, outbox, flink, exactly-once, event-driven]
sources:
  - { title: "Apache Kafka documentation (design)", url: "https://kafka.apache.org/documentation/#design", year: 2026 }
  - { title: "Debezium documentation", url: "https://debezium.io/documentation/", year: 2026 }
  - { title: "Apache Flink: stateful computations over data streams", url: "https://flink.apache.org/", year: 2026 }
  - { title: "The Log: What every software engineer should know (Jay Kreps)", url: "https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying", year: 2013 }
updated: 2026-12-11
---

## Learning goals
- Choose between a queue, a log and a pub/sub service.
- Size Kafka (partitions, brokers, retention) from throughput numbers.
- Achieve effectively-once processing end to end.
- Publish domain events reliably with CDC + outbox.
- Design stateful stream processing (windows, joins, watermarks) and reprocessing/backfills.

## Intuition
A **queue** hands each message to one worker and then forgets it. A **log** keeps an ordered, replayable record, and any number of readers can go back to any point. Logs make it possible to add new consumers later, rebuild derived stores and recover from bugs. That is why the log is the backbone of large data platforms.

## Mechanics

### 1. Kafka model

:::visual{id="kafka-partitions" caption="Keys hash to partitions; add consumers to a group; see rebalancing and per-partition lag."}
:::

- **Topic** → **partitions** (ordered, append-only, replicated; leader + followers; ISR). Ordering only **within a partition**, so the key determines ordering scope (e.g. `order_id`).
- **Consumer group:** each partition is consumed by one member; parallelism ≤ partitions.
- **Retention** by time/size; **compacted topics** keep latest value per key (changelog/state).
- **Tiered storage:** old segments offloaded to object storage, so brokers hold only hot data and retention can be months or years cheaply.
- **KRaft** replaced ZooKeeper for metadata (Kafka 4.x is ZooKeeper-free).
- Object-storage-native Kafka-API systems (WarpStream, Confluent Freight, AutoMQ, Redpanda's cloud topics) trade some latency for much lower cross-AZ network costs and zero local disks.

**Sizing example:** 2M events/s × 1 KB = 2 GB/s ingest. ×3 replication = 6 GB/s disk writes, plus fan-out reads (×consumers). With ~100–200 MB/s sustained per broker, you need 30–60+ brokers. Partitions: target ≤ ~10 MB/s per partition and enough partitions for max consumer parallelism → ~200–1,000 partitions for that topic. Cross-AZ replication traffic is often the biggest cloud bill line, so look at rack-aware/follower fetching.

### 2. Delivery semantics

:::visual{id="exactly-once" caption="Step from at-least-once duplicates to idempotent producer, transactions, and idempotent sink."}
:::

- **At-most-once:** commit offset before processing (may lose).
- **At-least-once:** process then commit (may duplicate). **Default; make consumers idempotent.**
- **Exactly-once (effectively-once):** idempotent producer (PID + sequence) + transactions (write outputs and consumer offsets atomically) inside Kafka; at the edges, **idempotent sinks** (upsert by event id, dedup table with TTL) are still required.

### 3. Reliable event publishing: CDC + outbox

:::visual{id="cdc-flow" caption="WAL → Debezium → Kafka → search, cache invalidation, lakehouse. Toggle the outbox table."}
:::

The **dual-write problem**: "write DB then publish to Kafka" fails halfway. Fixes:
- **Transactional outbox:** in the same DB transaction, insert into `outbox(event_id, aggregate_id, type, payload)`; a relay (Debezium outbox router or poller) publishes. Atomic and ordered per aggregate.
- **Pure CDC:** stream table changes as events. Good for replication and derived stores, but it leaks your schema. Use outbox for **domain events** and CDC for **data replication**.

### 4. Stream processing
- Engines: **Apache Flink** (stateful, event-time, exactly-once checkpoints; the reference choice at scale), Kafka Streams (library), Spark Structured Streaming (micro-batch), Beam/Dataflow, RisingWave/Materialize (streaming SQL / incremental views), ksqlDB.
- Concepts: **event time vs processing time**, **watermarks** (how late is late), windows (tumbling, sliding, session), **stateful joins** (stream-stream with time bounds, stream-table enrichment), **state backends** (RocksDB, incremental checkpoints to object storage), savepoints for upgrades.
- **Backpressure:** pull-based consumption; bounded buffers; autoscale on lag.

:::visual{id="backpressure" caption="Push a producer past consumer capacity; compare unbounded queue vs load shedding vs pull-based."}
:::

### 5. Architectures
- **Lambda:** batch layer + speed layer, merged at query time. Two codebases.
- **Kappa:** everything is a stream; reprocess by replaying the log. Needs long retention (tiered storage helps).
- **Streaming lakehouse:** Flink writes Iceberg/Paimon/Hudi tables continuously; batch and stream share tables.

### 6. Schemas & contracts
Schema registry (Avro/Protobuf/JSON Schema) with compatibility rules (backward/forward), **data contracts** owned by producers, versioned topics for breaking changes, PII tagging at the field level.

### 7. Multi-region streaming
MirrorMaker 2 / Confluent Cluster Linking / MSK Replicator. Pattern: **local writes to regional cluster → aggregate cluster** per region, consumer offsets translated for failover. Avoid infinite loops (prefix/header-based origin tags).

### 8. Pipelines at petabyte scale (what changes)
- **Ingest:** edge collectors → regional Kafka → lakehouse; batching + compression (zstd) on producers; sampling for low-value telemetry.
- **Dedup & late data:** event ids + watermarks; idempotent MERGE into tables.
- **Backfills:** replay from tiered log or recompute from lake snapshots; isolate backfill compute from live.
- **Cost:** cross-AZ/region traffic, small files, over-partitioning, infinite retention. Budget them.

## Scale ladder
:::scale-ladder
```yaml
- { rung: "≤1M users", do: "Managed queue (SQS/Cloud Tasks) or Postgres-backed jobs; no Kafka" }
- { rung: "10M", do: "Kafka (managed) for domain events + CDC; schema registry; outbox" }
- { rung: "100M", do: "Flink for real-time features; tiered storage; regional clusters; data contracts" }
- { rung: "1B / PB/day", do: "Multi-cluster federation, object-storage-native brokers for cost, streaming lakehouse, automated backfills; trillions of events/day (LinkedIn originated Kafka for this)" }
```
:::

## Trade-offs
:::tradeoffs
| Choice | Pick when | Avoid when |
|---|---|---|
| SQS / RabbitMQ | Work queues, per-message ack, delays | Replay, many consumers, ordering at scale |
| Kafka / Redpanda | Event backbone, replay, high throughput | Tiny scale, per-message routing logic |
| Pulsar | Multi-tenancy, geo-replication built in, queue+stream | Team lacks BookKeeper ops |
| Kinesis / Pub/Sub / Event Hubs | Serverless, cloud-native | Portability; very high sustained throughput cost |
| Flink | Stateful, event-time, large state | Simple stateless transforms (use consumers/Kafka Streams) |
:::

## Failure modes
Hot partition from skewed key; consumer rebalance storms; poison messages without DLQ; unbounded retention bills; reprocessing that double-sends emails (side effects must be idempotent); schema change breaks consumers.

## Interview angle
- **IC:** partition key, ordering, idempotent consumer.
- **EM:** ownership of topics and contracts; on-call for the platform.
- **Director:** build a streaming platform team vs managed (Confluent/MSK); cost governance.
- **Architect:** outbox vs CDC, exactly-once boundaries, replay strategy, multi-region offsets.

## Check yourself
:::quiz
```yaml
- q: "A topic has 12 partitions; you run 20 consumers in one group. What happens?"
  options: ["All 20 share load", "8 consumers sit idle", "Kafka creates 8 more partitions", "Ordering breaks"]
  answer: 1
  why: "Max parallelism per group equals partition count."
- q: "The outbox pattern solves…"
  options: ["Consumer lag", "Atomically updating state and publishing an event", "Schema evolution", "Hot partitions"]
  answer: 1
  why: "The event row commits in the same transaction as the state change."
```
:::

## Sources
See frontmatter.
