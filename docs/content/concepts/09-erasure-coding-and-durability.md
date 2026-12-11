---
title: Erasure coding & durability — how exabytes survive with ~1.4× overhead instead of 3×
slug: erasure-coding
track: concepts
order: 9
level: principal
minutes: 50
summary: Replication vs Reed-Solomon vs locally repairable codes, durability math, repair bandwidth, and how S3, Colossus, Tectonic and Azure Storage keep exabytes safe. When you inherit this from the cloud and when a PB-scale team must own it.
visuals: [erasure-coding, durability-calculator]
tags: [erasure-coding, durability, reed-solomon, lrc, storage]
sources:
  - { title: "Erasure Coding in Windows Azure Storage (LRC, USENIX ATC)", url: "https://www.usenix.org/conference/atc12/technical-sessions/presentation/huang", year: 2012 }
  - { title: "Facebook's Tectonic Filesystem: Efficiency from Exascale (FAST)", url: "https://www.usenix.org/conference/fast21/presentation/pan", year: 2021 }
  - { title: "A peek behind Colossus, Google's file system", url: "https://cloud.google.com/blog/products/storage-data-transfer/a-peek-behind-colossus-googles-file-system", year: 2021 }
  - { title: "Using scale to our advantage: dive deep on Amazon S3 (re:Invent notes)", url: "https://tinfoil-knight.github.io/notes/using-scale-to-our-advantage-...-and-yours-(dive-deep-on-amazon-s3)", year: 2024 }
updated: 2026-12-11
---

## Why you're reading this

At 1 EB, triple replication means buying **3 EB of disks**. Reed-Solomon (6+3) stores the same data with **1.5×** overhead and survives 3 lost fragments. That difference is about 1.5 EB of hardware: hundreds of millions of dollars, plus power and data-center space. Erasure coding is why exabyte storage is affordable at all.

## Where it shows up

S3 and every cloud object store, Google Colossus (Reed-Solomon), Azure Storage (LRC), Meta Tectonic (per-tenant RS encoding), HDFS 3 EC policies, Ceph, MinIO, Backblaze Vaults (17+3), Kafka/Northguard-like log tiering, archival tiers, GPU checkpoint storage.

## Who does it for you

| Where | Status | Notes |
|---|---|---|
| S3, GCS, Azure Blob, R2 | 🟢 | Erasure coded across AZs (S3 Standard ≥ 3 AZs; One Zone classes in one AZ). Designed for 11 nines durability |
| EBS / Persistent Disk | 🟢 | Replicated within an AZ: **not** a backup; snapshots go to object storage |
| HDFS 3 / Ceph / MinIO (self-run) | 🟡 | Pick EC policy (e.g. RS-6-3, RS-10-4), placement rules, repair throttles |
| Custom storage at EB scale | 🔴 | Codes, placement, repair scheduling, scrubbing, hardware lifecycle |

## How it works

:::visual{id="erasure-coding" caption="Split an object into k data + m parity fragments; lose any m; reconstruct. Compare storage overhead and repair traffic with 3× replication."}
:::

- **Replication (3×)**: overhead 200%, survives 2 losses, repair reads 1 copy. Fast and simple. Used for hot/small data and metadata.
- **Reed-Solomon RS(k, m)**: k data + m parity; any k of k+m reconstruct. RS(6,3) = 1.5×, survives 3; RS(10,4) = 1.4×, survives 4. **Repair cost**: rebuilding 1 fragment reads k fragments (k× the network traffic of replication).
- **Locally Repairable Codes (LRC)**: add local parities over subgroups so most single failures repair by reading a small group (e.g. 6 instead of 12). Azure's LRC(12,2,2) has ~1.33× overhead with faster repair.
- **Placement**: spread fragments across failure domains (disks → hosts → racks → AZs). Cross-AZ EC survives an AZ loss but repairs cross AZ links.
- **Write path**: small objects are packed into larger stripes (or kept replicated until sealed, then re-encoded). Colossus and Tectonic do this per file type.
- **Scrubbing**: background checksum verification finds silent corruption (bit rot) before a second failure makes it unrecoverable.

### Durability math (simplified)

:::visual{id="durability-calculator" caption="Inputs: AFR per disk, repair time, k, m, placement. Output: annual probability of loss and nines."}
:::

Probability of losing data ≈ probability that **m+1 fragments of the same stripe fail within one repair window**. Durability improves dramatically with **faster repair** (more parallel spindles = S3's scale advantage) and independent failure domains. At S3 scale, data from one customer is spread across a huge number of drives, so repairs and hot spots are absorbed by the fleet. S3 engineers describe tens of thousands of customers whose objects each span more than 10 million drives.

## When you must build it yourself

- You run your **own storage** at multi-PB (on-prem, colo, or bare metal for cost): HDFS/Ceph/MinIO EC choice and repair tuning are yours.
- You build a **log/table/vector store over raw disks or block storage** (most teams shouldn't; build on object storage instead).
- **Hot+cold tiering** policies: keep hot data replicated, re-encode cold data (Tectonic and Colossus do this automatically; on cloud you choose storage classes and lifecycle rules 🟡).

## Where the cloud falls short

- Durability ≠ **availability** ≠ **protection from yourself**. 11 nines doesn't help if you delete the bucket. Use versioning, Object Lock, separate-account backups.
- Single-AZ classes (S3 One Zone, Express One Zone) are cheaper and faster but lose data in an AZ disaster.
- Cross-**region** durability is your decision (replication cost + egress).
- At EB scale, the cloud's per-GB price includes its margin on EC efficiency. That's one reason Uber, Dropbox (Magic Pocket) and others evaluated or built their own storage, and why Uber's 1.5 EB HDFS lake moved to GCS only with careful bucket and cost design.

## How the giants did it

- **Google Colossus**: Reed-Solomon by default with clients doing encoding ("software RAID in the client"); custodians handle repair and rebalancing; some filesystems exceed 10 EB each.
- **Meta Tectonic**: one filesystem per data center at exabyte scale; blob storage uses fast replicated writes then RS encoding; warehouse uses RS directly; tenants choose per-file policies.
- **Azure Storage**: LRC to cut repair I/O.
- **Amazon S3**: ShardStore (log-structured, formally verified parts) on drives; erasure-coded shards spread widely so the fleet absorbs both repair and load.

## AI & agentic angle

- **Training checkpoints**: TB-scale written every N minutes by thousands of GPUs at once. Write fast to local NVMe or a replicated hot tier, then asynchronously erasure-code to object storage. Restores must read in parallel at high bandwidth (Meta trained Llama over its Tectonic block layer).
- **Datasets and agent exhaust**: cold, rarely-read traces and logs go to high-k EC archival classes; keep only distilled or indexed forms hot (see SD 19 capstone).
- **Vector indexes on object storage** (S3 Vectors, LanceDB) inherit object-store durability, so you don't need three replicas of a billion-vector index on SSD.

## Failure modes

Correlated failures (same disk batch, same power domain) beating independence assumptions; repair storms saturating networks after a rack loss; small objects in EC wasting space and IOPS; no scrubbing → latent sector errors discovered during rebuild.

## Interview angle

"Design S3" / "store 1 EB of photos": EC vs replication, stripe placement across AZs, repair bandwidth, metadata service, small-object packing, tiering.

## Check yourself

:::quiz
```yaml
- q: "RS(10,4) storage overhead and loss tolerance?"
  options: ["1.4×, any 4 fragments", "3×, 2 copies", "1.1×, 1 fragment", "2×, 4 fragments"]
  answer: 0
  why: "14 fragments for 10 of data; any 10 reconstruct."
- q: "Why do LRCs exist?"
  options: ["Lower storage overhead than RS always", "Cheaper single-fragment repair by reading a small local group", "Encryption", "Compression"]
  answer: 1
  why: "Most failures are single; local parity reduces repair reads."
```
:::

## Connections

Used in: SD 09 lakehouse, SD 18 hyperscalers, SD 19 capstone, Concepts 15; Problem bank #13, #33.

## Sources

See frontmatter.
