---
title: Partitioning & sharding — shard keys, hot keys, global data, resharding
slug: sharding
track: system-design
order: 5
level: advanced
minutes: 80
summary: How to split data across machines, where to put data that every shard needs, how to query across shards, and how to reshard live without downtime.
prerequisites: [db-internals, database-landscape]
visuals: [consistent-hash-ring, shard-split, hot-partition]
tags: [sharding, partitioning, consistent-hashing, resharding, hot-keys]
sources:
  - { title: "How Figma's databases team lived to tell the scale", url: "https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/", year: 2024 }
  - { title: "Herding elephants: lessons learned from sharding Postgres at Notion", url: "https://www.notion.com/blog/sharding-postgres-at-notion", year: 2021 }
  - { title: "Vitess documentation", url: "https://vitess.io/docs/", year: 2026 }
  - { title: "Dynamo: Amazon's Highly Available Key-value Store", url: "https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf", year: 2007 }
updated: 2026-12-11
---

## Learning goals

- Distinguish partitioning (within a node), functional/vertical sharding and horizontal sharding.
- Choose a shard key by access pattern, cardinality, skew and growth.
- Place **global/common data** correctly (reference tables, lookup directories, broadcast vs. single home).
- Execute cross-shard queries and transactions sensibly, or design them away.
- Reshard online (logical shards, dual writes / CDC, cutover).

## Intuition

Sharding is a **one-way door** that turns one database into N, and makes every query, migration, backup and incident N-times harder. Do it only for the tables that need it, and choose the key as if you can never change it, because changing it later is very expensive.

## Mechanics

### 1. Three kinds of splitting
- **Table partitioning** (inside one DB): `PARTITION BY RANGE (created_at)`. Cheap. Helps vacuum, retention (`DROP PARTITION`), pruning. Doesn't add write capacity.
- **Functional (vertical) sharding:** different tables/domains in different databases. Users DB, Orders DB, Chat DB. No cross-shard logic within a domain.
- **Horizontal sharding:** rows of one table spread across many databases by a **shard key**.

### 2. Partitioning schemes
| Scheme | How | Good | Bad |
|---|---|---|---|
| **Hash** | shard = hash(key) mod N or via ring | Even spread | Range scans hit all shards; resharding moves data unless using ring/logical shards |
| **Range** | key ranges per shard (Bigtable, HBase, Spanner, CockroachDB auto-split) | Range scans, auto-splitting | Hot spots on monotonically increasing keys (timestamps, auto-increment) |
| **Directory / lookup** | map key → shard in a table | Flexible moves, tenant pinning | Lookup service is critical path; cache it |
| **Geo** | by region/country | Latency + data residency | Users who move; cross-region features |
| **Consistent hashing** with vnodes | keys and nodes on a ring | Adding a node moves ~1/N keys | Needs vnodes for balance |

:::visual{id="consistent-hash-ring" caption="Add a node: only neighbouring arcs move. Increase vnodes to flatten the load."}
:::

**Logical shards ≫ physical shards.** Create many logical shards (e.g. 480 at Notion, 4096 in many Vitess/Citus setups) mapped onto few machines. Resharding becomes *moving whole logical shards*, not re-hashing rows. Notion picked 480 because it divides evenly by many machine counts.

### 3. Choosing the shard key
Criteria, in order:
1. **Locality of the dominant access pattern.** Most queries should hit one shard. SaaS → `tenant_id`/`workspace_id`. Consumer social → `user_id`. Chat → `channel_id`. Ride-hailing trips → `trip_id` or `city_id` (depends on queries).
2. **Cardinality and skew.** Millions of distinct keys, no key > ~1% of load (or a plan for it).
3. **Growth.** A tenant can't outgrow a shard, or you need sub-sharding (e.g. `(tenant_id, bucket)`).
4. **Transactions.** Invariants should live within one key (an order and its line items share `order_id`'s shard; co-locate by `tenant_id`).

Figma introduced **colos** (groups of tables sharing a shard key like `UserID`, `FileID` or `OrgID`) so related tables shard together and joins stay local.

### 4. Hot keys & partitions

:::visual{id="hot-partition" caption="Zipfian traffic: toggle salting, caching and request coalescing."}
:::

- **Read-hot** (celebrity profile, viral listing): cache with request coalescing, replicate the hot key to many cache nodes (key suffixing `k#1..k#n`), CDN.
- **Write-hot** (global counter, flash-sale inventory): **write sharding** (split counter into N sub-counters, sum on read), batching, CRDT counters, or a dedicated single-writer actor with queueing.
- **Time-hot** (all writes to "now"): hash prefix + time, or time-bucketed partition keys (`channel_id, bucket=week`) as Discord did to bound partition size.

### 5. Where does the common/global data live?

This is a classic senior interview follow-up.

| Data | Strategy |
|---|---|
| Small, read-mostly reference data (countries, currencies, plans, feature flags) | **Replicate to every shard** (broadcast tables / Citus reference tables / Vitess reference tables) or serve from a cache/config service |
| Global uniqueness (usernames, emails) | A **global, strongly consistent index** (separate unsharded DB or distributed SQL), checked transactionally or with reserve-then-commit |
| Key → shard directory | Small strongly-consistent store (etcd/ZK/Postgres) + aggressive caching in the router |
| Cross-tenant data (marketplace listings searched by everyone) | Shard the source of truth by owner; build a **global read model** (search index, materialized view) via CDC |
| Relationships across shards (follows, A→B payments) | Store **both directions** (edge stored on each side's shard) or in a dedicated graph/edge store; use sagas for multi-shard writes |
| Global aggregates (total GMV) | Stream to analytics; never compute by scatter-gather in OLTP |

### 6. Cross-shard queries and transactions
- **Scatter-gather:** router fans out to all shards and merges. Cost ∝ shards; p99 = slowest shard. Allow only for admin/low-QPS paths, with timeouts and limits.
- **Secondary indexes on non-shard keys:** global secondary index table sharded by the other key (e.g. `email → user_id`), kept in sync via CDC (eventually consistent) or dual write in the same txn if co-located.
- **Distributed transactions:** 2PC (Spanner/Cockroach/Vitess 2PC) — correct but slower and coordinator-dependent. Prefer **sagas** (local txn + compensations) with idempotency and the **outbox** pattern. Uber's LedgerStore offers strongly consistent indexes using an intent/commit pattern, and reserves them for use cases that need it.

### 7. Online resharding (the zero-downtime playbook)

:::visual{id="shard-split" caption="Logical shards move between hosts: snapshot, catch-up via change stream, verify, fence, flip routing."}
:::

1. **Logical sharding first:** route all queries through the shard-aware layer while data still lives in one DB. Figma did this so query, transaction and app changes ran in production *before* data moved, with rollback still possible.
2. **Provision** target hosts.
3. **Snapshot copy** of the logical shard (drop secondary indexes on target, rebuild afterwards — much faster).
4. **Catch-up** via logical replication / binlog / CDC.
5. **Verify** row counts + checksums; shadow reads compare old vs new.
6. **Cutover:** brief write fence (ms–seconds), wait for zero lag, flip the routing map (versioned, cached with short TTL), unfence.
7. **Cleanup** old data after a soak period.

Tools: Vitess `MoveTables`/`Reshard`, Citus shard rebalancer, CockroachDB/Spanner/TiDB automatic range splits, DynamoDB adaptive capacity (automatic), Cassandra token movement.

### 8. The routing layer
App-library routing (simple, every service must update), **proxy** (Vitess vtgate, Figma DBProxy which parses SQL to an AST to decide shard, ProxySQL, PgDog), or **native distributed DB** (routing hidden). Proxy also gives load-shedding, observability and replica hedging.

## Scale ladder

:::scale-ladder
```yaml
- { rung: "≤1M users", do: "Time-partition big tables; no sharding" }
- { rung: "10M", do: "Functional sharding by domain; pick future shard keys; add tenant_id/user_id to every table now" }
- { rung: "100M", do: "Horizontally shard 1–5 hottest tables via logical shards + proxy, or move them to distributed DB" }
- { rung: "1B", do: "Shards inside cells inside regions; geo-partition by home region; automated rebalancing" }
```
:::

## Trade-offs

:::tradeoffs
| Approach | Pick when | Avoid when |
|---|---|---|
| DIY sharding on RDS/Postgres (Figma, Notion) | Deep team expertise in the existing engine, need incremental path | Small team; can adopt a distributed DB early |
| Vitess / Citus | MySQL / Postgres shops wanting proven sharding | Heavy cross-shard joins |
| Distributed SQL | Want auto-sharding + transactions | Need full PG extension ecosystem; latency-critical single-region |
| DynamoDB / Cassandra | Key-based access, infinite scale, accept modelling constraints | Ad-hoc relational queries |
:::

## Failure modes

- Shard key = `created_at` → all writes hit the last shard.
- Router map cached too long after cutover → writes to the old shard (fence + versioned maps!).
- Scatter-gather on a user-facing endpoint → p99 explodes as shards grow.
- "Global" table left on shard 0 → shard 0 melts.
- Auto-increment ids collide across shards → use Snowflake ids / UUIDv7.

## Interview angle

- **IC:** shard key choice with numbers ("tenant_id; largest tenant is 0.5% of load").
- **EM:** a 3-phase migration with rollback, dark launches, and staffing.
- **Director:** build vs adopt (DIY vs Vitess vs distributed SQL), cost & risk.
- **Architect:** global data placement, cross-shard invariants, id generation, rebalancing automation.

## Check yourself

:::quiz
```yaml
- q: "Why create many more logical shards than physical machines?"
  options: ["Better compression", "Resharding becomes moving whole logical shards instead of rehashing rows", "Required by Postgres", "Reduces index size"]
  answer: 1
  why: "Mapping logical→physical can change without changing key→logical."
- q: "Usernames must be globally unique in a user_id-sharded system. Best approach?"
  options: ["Check every shard", "Global strongly-consistent username→user_id table", "Hash username to choose user shard", "Ignore and fix later"]
  answer: 1
  why: "A single authoritative uniqueness index avoids scatter-gather and races."
```
:::

## Sources

See frontmatter.
