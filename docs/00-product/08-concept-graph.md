# Concept Graph — how everything connects

The concept graph is the **source of truth for cross-links**. The build reads the YAML block below (zod-validated). It renders:
- `/map`: an interactive force-directed graph (d3-force for layout math only; SVG + motion for rendering). Filter by track, level or tag. Click a node to open its page.
- "Concepts behind this" chips at the bottom of every lesson.
- "Used in" panels on every concept page.
- "Practice this" links to problem-bank entries.

Edge types: `prereq` (A should be read before B), `uses` (B applies A), `case` (company case illustrates A), `practice` (problem exercises A), `ai` (AI application of A).

Validation rules (build fails otherwise):
1. Every node id resolves to a file (`track/slug`) or a problem id (`problem:NN`) or case id (`case:company`).
2. No `prereq` cycles.
3. Every concept has ≥ 2 `uses` edges and ≥ 1 `ai` edge.
4. Every SD/AI lesson has ≥ 1 incoming `uses` edge from a concept (except indexes).

```yaml
nodes:
  # concepts
  - concepts/consistent-hashing
  - concepts/consensus
  - concepts/quorums-replication
  - concepts/clocks-ordering
  - concepts/distributed-transactions
  - concepts/leases-fencing
  - concepts/gossip-membership
  - concepts/crdts
  - concepts/erasure-coding
  - concepts/sketches
  - concepts/idempotency
  - concepts/load-balancing
  - concepts/admission-control
  - concepts/merkle-anti-entropy
  - concepts/metadata-at-scale
  - concepts/cells-static-stability
  # system design
  - system-design/foundations
  - system-design/scale-ladder
  - system-design/db-internals
  - system-design/database-landscape
  - system-design/sharding
  - system-design/multi-region
  - system-design/caching
  - system-design/streaming
  - system-design/lakehouse
  - system-design/scaling-relational
  - system-design/app-layer
  - system-design/reliability-cost
  - system-design/case-studies
  - system-design/where-the-cloud-stops
  - system-design/hyperscaler-internals
  - system-design/capstone-zettabyte
  # ai
  - ai-systems/data-for-ai
  - ai-systems/rag-at-scale
  - ai-systems/agentic-systems
  - ai-systems/llm-serving
  - ai-systems/primitives-in-ai

edges:
  # prerequisites inside concepts
  - [concepts/quorums-replication, concepts/consensus, prereq]
  - [concepts/clocks-ordering, concepts/consensus, prereq]
  - [concepts/consensus, concepts/distributed-transactions, prereq]
  - [concepts/clocks-ordering, concepts/distributed-transactions, prereq]
  - [concepts/idempotency, concepts/distributed-transactions, prereq]
  - [concepts/consensus, concepts/leases-fencing, prereq]
  - [concepts/clocks-ordering, concepts/crdts, prereq]
  - [concepts/consistent-hashing, concepts/load-balancing, prereq]
  - [concepts/gossip-membership, concepts/load-balancing, prereq]
  - [concepts/consensus, concepts/metadata-at-scale, prereq]
  - [concepts/erasure-coding, concepts/metadata-at-scale, prereq]
  - [concepts/load-balancing, concepts/cells-static-stability, prereq]
  - [concepts/admission-control, concepts/cells-static-stability, prereq]
  # cross-track prerequisites
  - [system-design/foundations, concepts/consistent-hashing, prereq]
  - [system-design/sharding, concepts/consistent-hashing, prereq]
  - [concepts/cells-static-stability, system-design/where-the-cloud-stops, prereq]
  - [concepts/metadata-at-scale, system-design/hyperscaler-internals, prereq]
  - [system-design/where-the-cloud-stops, system-design/capstone-zettabyte, prereq]
  - [system-design/hyperscaler-internals, system-design/capstone-zettabyte, prereq]
  - [ai-systems/llm-serving, ai-systems/primitives-in-ai, prereq]
  - [ai-systems/agentic-systems, ai-systems/primitives-in-ai, prereq]
  # uses (concept → lesson)
  - [concepts/consistent-hashing, system-design/sharding, uses]
  - [concepts/consistent-hashing, system-design/caching, uses]
  - [concepts/consistent-hashing, system-design/streaming, uses]
  - [concepts/consensus, system-design/multi-region, uses]
  - [concepts/consensus, system-design/database-landscape, uses]
  - [concepts/quorums-replication, system-design/multi-region, uses]
  - [concepts/quorums-replication, system-design/scaling-relational, uses]
  - [concepts/quorums-replication, system-design/where-the-cloud-stops, uses]
  - [concepts/clocks-ordering, system-design/multi-region, uses]
  - [concepts/clocks-ordering, system-design/streaming, uses]
  - [concepts/distributed-transactions, system-design/sharding, uses]
  - [concepts/distributed-transactions, system-design/streaming, uses]
  - [concepts/leases-fencing, system-design/streaming, uses]
  - [concepts/leases-fencing, system-design/app-layer, uses]
  - [concepts/gossip-membership, system-design/app-layer, uses]
  - [concepts/gossip-membership, system-design/reliability-cost, uses]
  - [concepts/crdts, system-design/multi-region, uses]
  - [concepts/crdts, system-design/caching, uses]
  - [concepts/erasure-coding, system-design/lakehouse, uses]
  - [concepts/erasure-coding, system-design/hyperscaler-internals, uses]
  - [concepts/erasure-coding, system-design/capstone-zettabyte, uses]
  - [concepts/sketches, system-design/db-internals, uses]
  - [concepts/sketches, system-design/lakehouse, uses]
  - [concepts/sketches, system-design/capstone-zettabyte, uses]
  - [concepts/idempotency, system-design/streaming, uses]
  - [concepts/idempotency, system-design/app-layer, uses]
  - [concepts/load-balancing, system-design/app-layer, uses]
  - [concepts/load-balancing, system-design/multi-region, uses]
  - [concepts/admission-control, system-design/app-layer, uses]
  - [concepts/admission-control, system-design/scaling-relational, uses]
  - [concepts/merkle-anti-entropy, system-design/sharding, uses]
  - [concepts/merkle-anti-entropy, system-design/scaling-relational, uses]
  - [concepts/metadata-at-scale, system-design/lakehouse, uses]
  - [concepts/metadata-at-scale, system-design/capstone-zettabyte, uses]
  - [concepts/cells-static-stability, system-design/scale-ladder, uses]
  - [concepts/cells-static-stability, system-design/reliability-cost, uses]
  - [concepts/cells-static-stability, system-design/case-studies, uses]
  - [concepts/consistent-hashing, system-design/foundations, uses]
  # ai edges
  - [concepts/consistent-hashing, ai-systems/llm-serving, ai]
  - [concepts/consensus, ai-systems/agentic-systems, ai]
  - [concepts/quorums-replication, ai-systems/rag-at-scale, ai]
  - [concepts/clocks-ordering, ai-systems/agentic-systems, ai]
  - [concepts/distributed-transactions, ai-systems/agentic-systems, ai]
  - [concepts/leases-fencing, ai-systems/agentic-systems, ai]
  - [concepts/gossip-membership, ai-systems/llm-serving, ai]
  - [concepts/crdts, ai-systems/agentic-systems, ai]
  - [concepts/erasure-coding, ai-systems/primitives-in-ai, ai]
  - [concepts/sketches, ai-systems/data-for-ai, ai]
  - [concepts/idempotency, ai-systems/agentic-systems, ai]
  - [concepts/load-balancing, ai-systems/llm-serving, ai]
  - [concepts/admission-control, ai-systems/llm-serving, ai]
  - [concepts/merkle-anti-entropy, ai-systems/data-for-ai, ai]
  - [concepts/metadata-at-scale, ai-systems/data-for-ai, ai]
  - [concepts/cells-static-stability, ai-systems/agentic-systems, ai]
  - [system-design/capstone-zettabyte, ai-systems/agentic-systems, ai]
  # cases
  - [case:google, concepts/consensus, case]
  - [case:google, concepts/metadata-at-scale, case]
  - [case:google, concepts/clocks-ordering, case]
  - [case:meta, concepts/erasure-coding, case]
  - [case:meta, concepts/metadata-at-scale, case]
  - [case:microsoft, concepts/erasure-coding, case]
  - [case:amazon, concepts/cells-static-stability, case]
  - [case:amazon, concepts/quorums-replication, case]
  - [case:netflix, concepts/idempotency, case]
  - [case:linkedin, concepts/metadata-at-scale, case]
  - [case:discord, concepts/merkle-anti-entropy, case]
  - [case:figma, concepts/crdts, case]
  - [case:uber, concepts/distributed-transactions, case]
  - [case:openai, concepts/admission-control, case]
  # practice
  - [problem:04, concepts/quorums-replication, practice]
  - [problem:05, concepts/consistent-hashing, practice]
  - [problem:07, concepts/sketches, practice]
  - [problem:15, concepts/crdts, practice]
  - [problem:23, concepts/idempotency, practice]
  - [problem:24, concepts/distributed-transactions, practice]
  - [problem:27, concepts/sketches, practice]
  - [problem:33, concepts/erasure-coding, practice]
  - [problem:36, concepts/cells-static-stability, practice]
  - [problem:42, concepts/consensus, practice]
  - [problem:43, system-design/capstone-zettabyte, practice]
```
