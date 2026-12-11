---
title: Scaling Postgres, MySQL & RDS — how far one relational database really goes
slug: scaling-relational
track: system-design
order: 10
level: principal
minutes: 85
summary: The staircase from one RDS box to hundreds of shards, using OpenAI (one primary, ~50 replicas, 800M users), Figma (DBProxy horizontal sharding on RDS), Notion (480 logical shards), Uber Docstore (on MySQL) and the Vitess world.
prerequisites: [db-internals, sharding, multi-region]
visuals: [pg-scaling-path, replication-lag]
tags: [postgres, mysql, rds, aurora, pgbouncer, vitess, citus, sharding]
sources:
  - { title: "Scaling PostgreSQL to power 800 million ChatGPT users (OpenAI)", url: "https://openai.com/index/scaling-postgresql/", year: 2026 }
  - { title: "OpenAI scales single primary PostgreSQL (InfoQ)", url: "https://www.infoq.com/news/2026/02/openai-runs-chatgpt-postgres", year: 2026 }
  - { title: "How Figma's databases team lived to tell the scale", url: "https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/", year: 2024 }
  - { title: "PGKeeper: Building the bouncer we needed for Postgres (Figma)", url: "https://www.figma.com/blog/pgkeeper-building-the-bouncer-we-needed-for-postgres/", year: 2026 }
  - { title: "Herding elephants: sharding Postgres at Notion", url: "https://www.notion.com/blog/sharding-postgres-at-notion", year: 2021 }
  - { title: "Uber Docstore + CacheFront", url: "https://www.uber.com/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache/", year: 2024 }
updated: 2026-12-11
---

## Learning goals
- Walk the full scaling staircase and know what each step buys and costs.
- Quote real companies that stopped at each step, and why.
- Design a sharded Postgres/MySQL setup on managed RDS/Aurora/Cloud SQL without exotic databases.

## Intuition
The relational database is rarely the first thing that breaks. **Usage patterns** break first. A well-run single primary with replicas, pooling, caching and discipline can carry far more than most people expect. OpenAI ran ChatGPT's core Postgres for ~800M users on **one** Azure PostgreSQL primary with **~50 read replicas**, reaching millions of QPS (2026). The skill is knowing exactly which wall you're about to hit and how far away it is.

## Mechanics — the staircase

:::visual{id="pg-scaling-path" caption="Click each step: what it buys, what it costs, who stopped here."}
:::

| # | Step | Buys | Costs / limits | Real example |
|---|---|---|---|---|
| 1 | **Query & schema hygiene:** indexes, kill N+1, keyset pagination, avoid ORMs' worst patterns, statement timeouts | 2–10× | Discipline, reviews | Everyone |
| 2 | **Connection pooling** (PgBouncer transaction mode, RDS Proxy, PgCat, Odyssey; Figma built PGKeeper) | Thousands of clients on hundreds of backend connections | Session features (prepared statements, advisory locks) need care | OpenAI runs multiple PgBouncer pods on Kubernetes |
| 3 | **Vertical scale** (largest instance, NVMe, more RAM than working set) | 2–8× | Cost; hard ceiling; failover time | Figma ran on the largest RDS instance in 2020 |
| 4 | **Read replicas** (+ geo replicas) | Read scale ~linear | Lag, read-your-writes; replication fan-out load on primary (cascading replication helps) | OpenAI ~50 replicas, cascading replication |
| 5 | **Caching** + request coalescing | Removes 90%+ reads | Invalidation, stampedes | Universal |
| 6 | **Workload isolation:** separate critical vs non-critical traffic, rate limits per client, load shedding, lazy/batched writes | Protects the primary from noisy neighbours and retry storms | Product trade-offs | OpenAI isolated workloads and offloaded/limited writes |
| 7 | **Table partitioning** (declarative by time/tenant) | Vacuum, retention, pruning | Doesn't add write capacity | Common for events/logs |
| 8 | **Move write-heavy, shardable workloads off** to purpose-built stores (Cosmos DB/DynamoDB/Cassandra) | Primary write headroom | Two systems; consistency between them | OpenAI moved shardable write-heavy workloads elsewhere and didn't allow new tables on the main cluster |
| 9 | **Functional (vertical) sharding** — domains into separate DBs | N× write capacity for different domains | Cross-domain joins move to app/events | Figma (2022–23: split high-traffic tables into own DBs) |
| 10 | **Horizontal sharding** (logical shards → physical; proxy routing) | Near-linear write & storage scale | Cross-shard queries, resharding ops, schema changes ×N | Figma DBProxy (2024), Notion 480 logical shards, Instagram, Vitess users (Slack, GitHub, Shopify, YouTube origin) |
| 11 | **Distributed SQL** (Spanner, CockroachDB, Yugabyte, TiDB, Aurora DSQL, Citus) | Sharding + txns handled by engine | Latency, cost, compatibility gaps, migration | Many fintechs, SaaS at global scale |
| 12 | **In-house storage layer on MySQL/Postgres** | Total control at huge scale | Large permanent team | Uber Docstore (tens of PB, tens of millions req/s), Meta TAO over MySQL, Uber LedgerStore |

### Key techniques in detail
- **Pool sizing:** total backend connections ≈ (cores × 2–4); pooler in transaction mode; app pools small.
- **Replica routing:** reads tagged `consistency=strong|session|eventual`; session reads carry LSN to wait for.
- **Write reduction:** batch inserts (`COPY`, multi-row), avoid updating hot rows (append + aggregate), move counters to Redis, debounce "last_seen_at" writes.
- **Schema changes at scale:** expand → migrate → contract; online tools (gh-ost/pt-osc for MySQL; `CREATE INDEX CONCURRENTLY`, pg_repack, pgroll/Reshape for Postgres); never lock hot tables; set `lock_timeout`.
- **Vacuum & wraparound:** per-table autovacuum tuning, monitor `age(datfrozenxid)`, avoid long transactions; partition to make vacuum cheap.
- **Backups at scale:** storage snapshots + WAL archiving (pgBackRest/WAL-G); measure restore time, not backup time.
- **Upgrades:** logical replication-based blue/green (RDS Blue/Green Deployments) for major versions.
- **Sharding on RDS (the Figma recipe):** colos by shard key → logical sharding via views + proxy while still on one DB → physical split using logical replication → DBProxy parses SQL to AST, routes, sheds load, hedges replicas → keep SQL subset supported to what's safe (Figma deliberately did not build a full Postgres-compatible engine).
- **Notion recipe:** 480 logical shards (schemas) across 32 physical DBs at first; shard key = workspace id; dual-write + backfill + verification + cutover; later resharded onto more machines.

### When to stop climbing and switch
Switch to a distributed store when **(a)** a single tenant/entity can't fit one shard, **(b)** you need multi-region writes with strong consistency, or **(c)** the operational load of N shards exceeds the cost/risk of migration (some argue Figma could have bought rather than built; the team chose its deep RDS expertise and an incremental path, which is itself a defensible leadership trade-off).

## Scale ladder
:::scale-ladder
```yaml
- { rung: "1M users", do: "Steps 1–5" }
- { rung: "10M", do: "+ 6, 7, 9; plan 10" }
- { rung: "100M", do: "+ 8, 10 (or 11) for hottest domains" }
- { rung: "1B", do: "OpenAI-style read-heavy single primary is possible for some workloads; write-heavy domains need 10/11/12" }
```
:::

## Trade-offs
:::tradeoffs
| Option | Pick when | Avoid when |
|---|---|---|
| Stay single-primary + replicas | Read-heavy (>90% reads), write growth slow | Write-heavy growth |
| Vitess (MySQL) | Proven at YouTube/Slack scale; mature resharding | Postgres shop |
| Citus | Multi-tenant SaaS on Postgres | Global multi-region writes |
| Custom proxy (Figma) | Deep in-house PG expertise, specific needs | Small team |
| Distributed SQL | Greenfield global product | Heavy PG-extension use |
:::

## Failure modes
Connection storms on failover; replica lag cascade after a big write burst; retry amplification (OpenAI explicitly called this out); long migrations holding locks; vacuum falling behind on hot tables; analytics queries on primary.

## Interview angle
- "How far can Postgres go?" → answer with the staircase and the OpenAI/Figma/Notion data points; then state *your* trigger metrics (primary CPU > 60% at peak, WAL rate, largest table size growth/month, vacuum duration).
- **Director:** total cost of DIY sharding (people × years) vs managed distributed DB; risk of each migration.

## Check yourself
:::quiz
```yaml
- q: "Adding read replicas will NOT fix…"
  options: ["Read QPS", "Write throughput on the primary", "Geo read latency", "Analytics isolation"]
  answer: 1
  why: "Replicas replay every write; they add read capacity only."
- q: "What did Figma do before physically moving data to shards?"
  options: ["Switched to MySQL", "Logical sharding: routed queries as if sharded while data stayed on one DB", "Bought Spanner", "Paused writes for a weekend"]
  answer: 1
  why: "It de-risked the query/txn changes with an easy rollback."
```
:::

## Sources
See frontmatter.
