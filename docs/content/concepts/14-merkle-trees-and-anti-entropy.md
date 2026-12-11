---
title: Merkle trees & anti-entropy — finding differences in billions of records cheaply
slug: merkle-anti-entropy
track: concepts
order: 14
level: advanced
minutes: 35
summary: Hash trees let two replicas compare huge datasets by exchanging a few hashes. Used for repair (Cassandra, Dynamo), sync (Git, IPFS), verification (S3 checksums, data migrations), and content-addressed dedup for AI datasets.
visuals: [merkle-sync]
tags: [merkle-tree, anti-entropy, repair, verification, content-addressing]
sources:
  - { title: "Dynamo: Amazon's Highly Available Key-value Store", url: "https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf", year: 2007 }
  - { title: "Cassandra repair documentation", url: "https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html", year: 2026 }
  - { title: "How Discord stores trillions of messages", url: "https://discord.com/blog/how-discord-stores-trillions-of-messages", year: 2023 }
updated: 2026-12-11
---

## Why you're reading this

Two replicas each hold 2 billion rows and should be identical. Shipping all rows to compare would move terabytes. With a Merkle tree, replicas exchange root hashes. If those match you're done. If not, you descend only into the subtrees that differ, so a handful of differing rows costs **O(d · log n)** hashes to locate.

## Where it shows up

Cassandra/ScyllaDB repair, Dynamo/Riak anti-entropy, Git and content-addressed stores, IPFS, ZFS/Btrfs checksums, certificate transparency logs, blockchains, **zero-downtime data migrations** (verify source vs target), backup verification, dataset versioning (lakeFS, DVC).

## Who does it for you

| Where | Status |
|---|---|
| DynamoDB, S3, managed Cassandra (Keyspaces/Astra) internal repair | 🟢 |
| S3 additional checksums (CRC32C/SHA-256) on upload, multipart checksums | 🟡 use them |
| Self-run Cassandra/Scylla repair scheduling (Reaper), Scylla row-level repair | 🟡 you schedule it, or tombstones resurrect deleted data |
| Migration verification, cross-system reconciliation (DB ↔ lake ↔ search) | 🟠/🔴 |

## How it works

:::visual{id="merkle-sync" caption="Two replicas build trees over key ranges; compare top-down; only mismatching leaves are streamed."}
:::

1. Partition the key range into leaves (e.g. 2^15 buckets). Hash each bucket's contents.
2. Parent hash = hash(children). Root summarizes everything.
3. Compare roots; recurse into differing children; stream differing buckets.
4. Rebuild trees incrementally or per repair (Cassandra validation compactions build them, which is I/O heavy).

Related ideas: **content addressing** (key = hash(content), so identical content dedups automatically), **rolling checksums** (rsync), **hash chains** for tamper-evident logs (ledgers).

## When you must build it yourself

- **Data migrations** (Discord's trillions of messages, Notion/Figma re-sharding): compare source vs target by range checksums before cutover.
- **Reconciliation** between systems of record and derived stores (search index, cache, lakehouse) at PB scale: compute per-partition checksums/row counts and diff them, never full joins.
- **Cross-cloud/cross-region replication** you implemented yourself.

## Where the cloud falls short

Managed services verify their *own* replicas. Nothing verifies that your search index, warehouse table and OLTP database agree. That's application-level anti-entropy.

## How the giants did it

Amazon Dynamo (per-key-range Merkle trees), Cassandra repair, Git's object model, Google certificate transparency, Uber LedgerStore's verifiable completeness and correctness guarantees for financial records.

## AI & agentic angle

- **Dataset versioning & dedup**: content-addressed chunks (hash of text) let RAG pipelines detect changed documents and re-embed only changed chunks.
- **Training data provenance**: Merkle roots over dataset shards prove exactly which data a model saw.
- **Agent audit logs**: hash-chained step logs make tampering detectable, which matters for regulated agent actions.
- **Index consistency**: periodically compare doc-id sets per tenant between the source store and the vector index (sketch- or Merkle-based) to find missed upserts and deletes.

## Failure modes

Repairs never run (deleted data resurrects after `gc_grace_seconds`); validation compaction overloads nodes; checksums computed on different serializations (false mismatches).

## Interview angle

"How do you verify a live migration of 5 TB before cutover?" → range checksums/Merkle compare + shadow reads + sampled deep compare.

## Check yourself

:::quiz
```yaml
- q: "Two replicas differ in 3 rows out of 1 billion. Merkle comparison cost scales roughly with…"
  options: ["1 billion", "3 × log(1 billion)", "sqrt(1 billion)", "Constant"]
  answer: 1
  why: "Only paths to differing leaves are explored."
```
:::

## Connections

Used in: Concepts 03, 08; SD 05 resharding, SD 10 migrations; AI 01 pipelines.

## Sources

See frontmatter.
