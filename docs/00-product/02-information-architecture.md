# Information Architecture

## Routes

| Route | Page | Notes |
|---|---|---|
| `/` | Home | Hero ("Design for the next 1000×"), Scale Slider demo, track cards, "continue where you left off" |
| `/learn` | Track picker | System Design · Concepts · AI Systems |
| `/learn/[track]` | Track index | Module list with progress rings, estimated time, difficulty |
| `/learn/[track]/[slug]` | Lesson | 3-column on desktop: left module nav, centre content, right sticky TOC + scale slider |
| `/compare/databases` | Database Atlas | Filter, sort, compare up to 4 side-by-side, "pick for me" wizard |
| `/practice` | Problem Bank | Filter by domain, scale, level (IC/EM/Dir/Arch) |
| `/practice/[slug]` | Problem | Prompt → timer → whiteboard → reveal rung-by-rung solution → rubric |
| `/glossary` | Glossary | A–Z, every term links to lesson anchor |
| `/map` | Concept graph | Interactive graph of concepts ↔ lessons ↔ problems ↔ case studies (spec: 08-concept-graph) |
| `/cloud` | Responsibility matrix | Full-page version of `responsibility-matrix`: who does what on AWS/GCP/Azure, per building block |
| `/cheatsheets` | Printable one-pagers | Latency numbers, back-of-envelope, DB picker, consistency models |

## Navigation

- **Top bar:** logo wordmark "ScaleAtlas", Learn, Databases, Practice, Cheatsheets, search (⌘K), theme toggle.
- **Lesson left rail:** track modules, each with progress ring.
- **Lesson right rail:** TOC (scroll-spy) + **mini Scale Slider** (changes all `:::scale-ladder` blocks + `ScaleMorph` visuals on the page).
- **Bottom of lesson:** Check yourself quiz → "Next lesson" card → "Practice this" link to 1–2 problems → **"Concepts behind this"** chips (from concept graph) → **"Who does it for you"** mini-matrix where relevant.
- **Cross-track learning path:** SD 01–02 → Concepts 01–04 → SD 03–06 → Concepts 05–08 → SD 07–10 → Concepts 09–16 → SD 11–19 → AI 01–06.

## Track structure

### System Design (`docs/content/system-design/`)
00 index · 01 Foundations · 02 Scale Ladder · 03 Storage engines & DB internals · 04 Database landscape · 05 Partitioning & sharding · 06 Replication, consistency & multi-region · 07 Caching · 08 Streaming & event pipelines · 09 Lakehouse & petabyte analytics · 10 Scaling Postgres/MySQL/RDS · 11 Application-layer scaling · 12 Reliability, observability & cost · 13 Case studies · 14 Problem bank · 15 Leadership interview playbook · 16 Cloud & OSS reference map · 17 Where the cloud stops · 18 Hyperscaler internals · 19 Capstone: agent-era data platform (1 PB → 1 EB/day)

### Concepts (`docs/content/concepts/`)
00 index · 01 Consistent hashing · 02 Consensus · 03 Quorums & replication protocols · 04 Time, clocks & ordering · 05 Distributed transactions · 06 Leases, leader election & fencing · 07 Membership, gossip & failure detection · 08 CRDTs & conflict resolution · 09 Erasure coding & durability · 10 Bloom filters & sketches · 11 Idempotency & exactly-once · 12 Load balancing & routing · 13 Admission control & backpressure · 14 Merkle trees & anti-entropy · 15 Metadata at scale · 16 Cells, control planes & static stability

Every concept page shows a **ResponsibilityBadge** strip (Managed / Configure / Assemble / Build) and a "Used in" panel generated from the concept graph.

### AI Systems (`docs/content/ai-systems/`)
00 index · 01 Data foundations for AI · 02 RAG at scale · 03 Agentic systems architecture · 04 LLM inference & serving infra · 05 AI system design problem bank · 06 Distributed primitives in AI systems

## Glossary seeding

Every term in **bold-italic** (`***term***`) inside lessons is auto-collected into the glossary with its first-use lesson as anchor.
