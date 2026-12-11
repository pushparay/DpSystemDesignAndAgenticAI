---
title: Consistent hashing (and rendezvous, jump, Maglev)
slug: consistent-hashing
track: concepts
order: 1
level: intermediate
minutes: 45
summary: Map keys to servers so that adding or removing a server moves only a small fraction of keys. Where the cloud already does it, when you must do it, and why LLM inference routers now depend on it.
visuals: [consistent-hash-ring, maglev-table, kv-aware-routing]
tags: [hashing, partitioning, load-balancing, caching, ai-routing]
sources:
  - { title: "Consistent Hashing and Random Trees (Karger et al., STOC)", url: "https://dl.acm.org/doi/10.1145/258533.258660", year: 1997 }
  - { title: "Dynamo: Amazon's Highly Available Key-value Store", url: "https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf", year: 2007 }
  - { title: "Maglev: A Fast and Reliable Software Network Load Balancer (NSDI)", url: "https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/", year: 2016 }
  - { title: "A Fast, Minimal Memory, Consistent Hash Algorithm (Jump hash)", url: "https://arxiv.org/abs/1406.2294", year: 2014 }
  - { title: "Master KV cache aware routing with llm-d (Red Hat)", url: "https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference", year: 2025 }
updated: 2026-12-11
---

## Why you're reading this

You have 10 cache servers and route with `hash(key) % 10`. Traffic grows and you add an 11th. Now `% 11` sends **~91% of keys to a different server**: every cache misses at once, the database gets the full load, and you're down. Consistent hashing makes adding the 11th server move only **~1/11 of keys**.

The same problem shows up wherever a key must "live" somewhere: cache nodes, DB partitions, Kafka-like log shards, WebSocket gateways, rate-limit counters, and now **GPU replicas that hold a conversation's KV cache**.

## Where it shows up

Dynamo/DynamoDB partitioning lineage, Cassandra/ScyllaDB token rings, Riak, memcached clients (ketama), Envoy/NGINX `ring_hash` and `maglev` LB policies, Google Maglev L4 load balancers, Discord routing a channel's requests to one data-service instance, CDN request routing to cache shards, sticky routing in LLM inference (prefix/KV-cache affinity).

## Who does it for you

| Where | Status | What happens behind the scenes |
|---|---|---|
| DynamoDB, Cosmos DB, Bigtable, Spanner | 🟢 Managed | Range/hash partitions split and move automatically; you only choose the **partition key** |
| Cassandra / ScyllaDB (self-run or Keyspaces/Astra) | 🟡 Configure | Token ring with vnodes (`num_tokens`); you pick vnode count, replication strategy, rack awareness |
| ElastiCache / Memorystore Redis Cluster | 🟢/🟡 | 16,384 **hash slots** (CRC16) mapped to shards; resharding moves slots; client must handle MOVED/ASK redirects |
| Memcached fleet, custom caches | 🟠 Assemble | Client-side ketama ring or rendezvous hashing in your library |
| L4/L7 load balancers (ALB, Cloud LB, Envoy) | 🟡 | Choose `ring_hash`/`maglev` for affinity; defaults are round-robin/least-request |
| Your own sharded service (WebSocket gateways, actors, LLM pods) | 🔴 Build | You own the ring, membership, rebalancing and hot-key handling |

**Takeaway:** in managed databases the cloud hides the ring, but **the partition key is still your decision** and hot partitions are still your problem.

## How it works

:::visual{id="consistent-hash-ring" caption="Add a node: only the arc between it and its predecessor moves. Raise vnodes to smooth load."}
:::

1. Hash each **node** to many points on a ring of size 2^64 (vnodes, e.g. 128–256 per node).
2. Hash each **key** to a point; walk clockwise to the first node point → owner.
3. **Replication:** the next N−1 distinct nodes clockwise are replicas (Dynamo preference list).
4. Add a node → it takes over the arcs just before its points; only those keys move (≈ K/N).
5. Remove a node → its arcs go to successors.

Load balance: with 1 point per node, the max/avg load can be ~log N × worse; vnodes (100+) bring std-dev to a few %. **Weighted nodes** get proportionally more vnodes.

### Variants

| Algorithm | Idea | Pros | Cons | Used in |
|---|---|---|---|---|
| **Ring + vnodes** | as above | Simple, supports replicas | Memory for vnodes, uneven without many | Cassandra, Dynamo, ketama |
| **Rendezvous (HRW)** | owner = node with highest `hash(key, node)` | No ring, perfect minimal movement, easy weights | O(N) per lookup (fine to ~1000 nodes) | Many LBs, Ceph-like ideas |
| **Jump hash** | arithmetic, O(log N), no memory | Very fast, perfectly balanced | Nodes must be numbered 0..N−1; can only remove the last | Sharded storage with stable numbering |
| **Maglev** | precomputed lookup table (prime size M ≫ N) filled by per-node permutations | O(1) lookup, near-perfect balance, minimal disruption | Table rebuild on change | Google Maglev, Envoy `maglev` |
| **Bounded-load consistent hashing** | cap each node at (1+ε)×avg; overflow to next | Prevents hot nodes | Slightly more movement | Vimeo/HAProxy, Google Cloud Pub/Sub |
| **Hash slots** | fixed slots (16,384) → nodes via a table | Explicit, easy migration | Needs a slot map and redirects | Redis Cluster |
| **Range partitioning with auto-split** | ordered key ranges split when hot/big | Range scans; adaptive | Sequential-key hot spots | Bigtable, Spanner, CockroachDB, HBase |

:::visual{id="maglev-table" caption="Fill a Maglev lookup table from per-backend permutations; remove a backend and count changed entries."}
:::

## When you must build it yourself

- You run a **stateful fleet** that the cloud doesn't partition for you: WebSocket/presence gateways, game servers, actor systems, in-memory feature caches, **GPU inference pods with KV caches**, stream processors with local state.
- You need **tenant-aware placement** (big tenants pinned, small tenants hashed), so you use a **directory + hashing hybrid**.
- You run a **multi-region** fleet and need region-local rings plus a global mapping of tenant → home region.
- At PB scale, rebalancing **data movement cost** dominates. You need movement budgets, throttled rebalancing and placement that is aware of racks and AZs (Cassandra's `NetworkTopologyStrategy`; Ceph's CRUSH).

## Where the cloud falls short

- Managed partitioning is **per service**: DynamoDB partitions your table, but your cache, your queue consumers and your GPU pods each need their own affinity.
- **Hot keys aren't solved by hashing**: hashing spreads *keys*, not *load per key*. A celebrity key still lands on one partition (DynamoDB has adaptive capacity/split-for-heat, but a single item still has per-item limits).
- Cross-region: rings are regional; a global placement layer is yours to build.

## How the giants did it

- **Amazon Dynamo (2007):** ring + vnodes + preference lists + hinted handoff, the template for Cassandra/Riak.
- **Google Maglev:** software L4 LB with consistent-hash lookup tables so connections survive LB and backend changes.
- **Discord:** routes all requests for a channel to the same data-service instance so it can coalesce duplicate reads.
- **Netflix EVCache:** client-side consistent hashing over memcached replicas, with cross-zone replication.

## AI & agentic angle

- **KV-cache-aware / prefix-affinity routing:** LLM servers keep the attention state (KV cache) of prompts they've seen. Round-robin scatters requests with a shared prefix, so the prefix gets recomputed on every replica. Routers like llm-d's endpoint picker score pods by cached prefix and load. Consistent hashing on a **prefix hash** (with bounded load) is the simple version of this. Agentic workloads, with long shared system prompts and tool schemas, gain the most.

:::visual{id="kv-aware-routing" caption="Requests sharing a system prompt: round-robin vs prefix-hash with bounded load vs cache-index scoring."}
:::

- **Agent sessions:** route all steps of a session to the worker holding its warm state (sandbox, file cache), using a hash of session_id with failover to the next node on the ring.
- **Vector index shards:** tenants → shards by hashing; big tenants get dedicated shards (directory override).
- **Embedding/feature caches:** consistent hashing across cache nodes so scaling events don't trigger mass re-embedding calls.

## Failure modes

Too few vnodes → one node gets 2× load; naive `% N` in a "temporary" script that becomes permanent; hot key melts one node; rebalancing storm saturates the network; clients with **different ring views** send writes to different owners (needs membership agreement, see 07).

## Interview angle

- **IC:** explain the ring, vnodes, and % keys moved when adding a node.
- **Architect:** pick ring vs range vs directory per workload; handle hot keys with bounded load + replication + coalescing.
- **EM/Director:** know when it's hidden by managed services vs owned by your team (stateful fleets, GPU routing).

## Check yourself

:::quiz
```yaml
- q: "With mod-N hashing, going from 10 to 11 servers moves roughly what fraction of keys?"
  options: ["~9%", "~50%", "~91%", "0%"]
  answer: 2
  why: "A key stays only if hash % 10 == hash % 11, which happens for ~1/11 of keys."
- q: "Why does an LLM inference router benefit from consistent hashing on a prompt-prefix hash?"
  options: ["Encrypts prompts", "Sends shared prefixes to the replica that already has their KV cache", "Reduces model size", "Improves tokenization"]
  answer: 1
  why: "Cache hits skip prefill compute, cutting time-to-first-token and GPU cost."
```
:::

## Connections

Prerequisites: System Design 05 (sharding). Used in: SD 07 caching, SD 08 Kafka partitioning, SD 11 load balancing, Concepts 03, 12, AI 04 serving, Problem bank #4, #5, #10, #16.

## Sources

See frontmatter.
