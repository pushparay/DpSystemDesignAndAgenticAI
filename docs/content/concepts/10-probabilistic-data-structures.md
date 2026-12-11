---
title: Bloom filters & sketches — HyperLogLog, Count-Min, t-digest, MinHash
slug: sketches
track: concepts
order: 10
level: intermediate
minutes: 40
summary: Small-memory structures that answer membership, cardinality, frequency, quantile and similarity questions over billions of items with bounded error. Where databases already use them, and where you'll use them for dedup, analytics and AI data pipelines.
visuals: [bloom-hll-playground]
tags: [bloom-filter, hyperloglog, count-min, t-digest, minhash, dedup]
sources:
  - { title: "HyperLogLog in Practice (Google)", url: "https://research.google/pubs/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/", year: 2013 }
  - { title: "An Improved Data Stream Summary: The Count-Min Sketch", url: "http://dimacs.rutgers.edu/~graham/pubs/papers/cm-full.pdf", year: 2005 }
  - { title: "Computing Extremely Accurate Quantiles Using t-Digests", url: "https://arxiv.org/abs/1902.04023", year: 2019 }
  - { title: "Deduplicating Training Data Makes Language Models Better", url: "https://arxiv.org/abs/2107.06499", year: 2021 }
updated: 2026-12-11
---

## Why you're reading this

"How many unique users visited today?" across 50 billion events: an exact distinct count needs memory for every id. HyperLogLog answers within ~1% using **12 KB**. "Have we already crawled this URL?" across 10 billion URLs: a Bloom filter answers with ~1% false positives using ~1.2 GB instead of hundreds of GB. Past petabyte scale, **approximate answers with known error** are the standard tool.

## Where it shows up

LSM-tree read paths (Bloom filters per SSTable), Parquet/ORC indexes, approximate SQL functions in every warehouse, Redis probabilistic modules, CDN cache admission (TinyLFU), crawler frontiers, streaming dedup, trending/heavy-hitter detection, latency percentiles in monitoring, and near-duplicate detection in web and LLM training corpora.

## Who does it for you

| Where | Status |
|---|---|
| Inside DB engines (Bloom filters in LSM stores, Parquet/ORC bloom indexes) | 🟢 |
| SQL approx functions (BigQuery, Snowflake, Redshift, Trino, ClickHouse, Druid, Pinot) | 🟢 use them |
| Redis Bloom/HLL/CMS/TopK/t-digest modules (Redis Stack/8) | 🟡 |
| Pre-aggregated sketch columns in your lakehouse (Apache DataSketches) | 🟠 |
| Custom streaming dedup, crawler frontiers, training-data dedup | 🔴 |

## How it works — the toolkit

| Structure | Question | Error | Memory | Where you've used it without knowing |
|---|---|---|---|---|
| **Bloom filter** | Is x in the set? (no false negatives) | false positive rate p | ~1.44·log2(1/p) bits/item (≈10 bits for 1%) | LSM SSTable lookups (RocksDB, Cassandra), CDN cache admission, Chrome safe browsing (historically) |
| **Cuckoo / XOR / ribbon filters** | same, supports delete / smaller | p | smaller than Bloom | RocksDB ribbon filters |
| **HyperLogLog** | how many distinct? | ~1.04/√m (m registers) | KB | Redis `PFCOUNT`, BigQuery `APPROX_COUNT_DISTINCT`, Presto/Trino `approx_distinct`, Druid/Pinot |
| **Count-Min Sketch** | how often has x appeared? (overestimates) | ε·N with prob 1−δ | w×d counters | heavy hitters, rate limiting by key, network telemetry |
| **Top-K (Space-Saving / heavy keepers)** | top-k frequent | bounded | k counters | trending topics, hot-key detection |
| **t-digest / KLL / DDSketch** | p50/p99/p999 | relative/rank error | KB | Prometheus/Datadog-like latency percentiles, Spark `percentile_approx` |
| **MinHash + LSH** | how similar are two sets? | variance ~1/√k | k hashes per doc | near-duplicate detection (web, training data) |
| **SimHash** | near-duplicate documents | Hamming distance | 64 bits per doc | web crawl dedup |

:::visual{id="bloom-hll-playground" caption="Insert items; watch Bloom bits fill and false-positive rate rise; HLL registers estimate distinct count; merge two sketches."}
:::

**Key property:** most of these **merge** (union of Bloom filters = OR; HLL = element-wise max; CMS = add). That makes them ideal for distributed aggregation: compute per partition, per hour or per region, and merge.

## When you must build it yourself

- **Streaming dedup** at millions of events/s with bounded memory: time-windowed Bloom filters per partition (rotate hourly).
- **Rollups at PB scale**: store HLL/t-digest sketches per (dimension, hour) in gold tables so dashboards merge sketches instead of rescanning raw data. This often cuts query cost 100–1000×.
- **Hot-key detection** in caches and partitions with a CMS/Top-K in the client or proxy.

## Where the cloud falls short

Approx SQL functions compute over raw data each time; persisted, mergeable sketches as a data product are your design. Cross-engine sketch compatibility (HLL formats differ) requires standardizing (DataSketches).

## How the giants did it

Google's HLL++ (used across Google analytics and BigQuery); Meta's Presto approx functions; Twitter/X and LinkedIn heavy-hitter sketches for trending; Netflix Atlas percentiles; Common Crawl/LLM data teams using MinHash-LSH for near-dedup.

## AI & agentic angle

- **Training data dedup**: MinHash-LSH near-duplicate removal over trillions of tokens measurably improves LLM quality and reduces memorization; exact dedup via hashing + Bloom filters.
- **RAG ingest**: skip re-embedding unchanged chunks (content hash + Bloom filter), which saves large embedding bills.
- **Agent telemetry**: HLL for unique tools/users per agent per day; t-digest for step latency percentiles; CMS to find the prompts/tools driving cost.
- **Semantic cache admission**: a Bloom/CMS "seen at least twice" filter before caching an LLM answer (TinyLFU-style admission).

## Failure modes

Undersized Bloom filters (FPR explodes); forgetting that CMS overestimates; mixing incompatible HLL implementations; using approximate counts for billing or legal reporting.

## Interview angle

Problem bank #7 (crawler), #14 (typeahead top-k), #27 (ad clicks), #28 (metrics): name the sketch, its error, its memory, and how it merges.

## Check yourself

:::quiz
```yaml
- q: "A Bloom filter says 'present'. What do you know?"
  options: ["Definitely present", "Possibly present (false positive possible)", "Definitely absent", "Nothing"]
  answer: 1
  why: "Bloom filters have no false negatives, but can have false positives."
- q: "Why are HLL sketches great for distributed rollups?"
  options: ["Exact", "Mergeable by element-wise max", "Encrypted", "Ordered"]
  answer: 1
  why: "Per-partition sketches merge into a global estimate without raw data."
```
:::

## Connections

Used in: SD 03 (LSM bloom filters), SD 09 lakehouse rollups, SD 19 capstone, Concepts 13, 14; AI 01/02.

## Sources

See frontmatter.
