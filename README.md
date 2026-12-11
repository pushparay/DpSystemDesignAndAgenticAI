# ScaleAtlas — Systems at Every Scale

An interactive learning site for **principal / architect / EM / Director-level system design**, from 1,000 users to exabytes of data, plus a **Data → AI → Agentic systems** track.

This repo is **docs-first**. Every feature, page, visual and lesson is specified in `docs/` before any code is written. Claude Code reads `CLAUDE.md`, then the specs, then builds.

## How to use this repo with Claude Code

```bash
# 1. open the repo in Claude Code
claude

# 2. scaffold the site from the specs
/build-section foundation        # app shell, design system, MDX pipeline, visual engine

# 3. build content sections one at a time
/build-section system-design
/build-section ai-systems

# 4. add or deepen a lesson later
/add-lesson system-design "Geo-partitioned Postgres for a global fintech"

# 5. add an animated visual to any lesson
/add-visual docs/content/system-design/06-replication-consistency-multiregion.md quorum-sim

# 6. review a lesson for depth + accuracy before shipping
/review-lesson docs/content/system-design/04-database-landscape.md

# 7. ship
/deploy
```

## Map of the docs

```
CLAUDE.md                         ← rules Claude Code must follow (read first)
.claude/commands/                 ← slash commands (build-section, add-lesson, add-visual, review-lesson, deploy)
docs/
  00-product/                     ← WHAT we build and HOW it looks/works
    01-PRD.md
    02-information-architecture.md
    03-design-system.md           ← Wise-inspired tokens, type, motion
    04-interactive-components.md  ← every animated/interactive widget spec
    05-content-schema.md          ← MDX frontmatter + directives contract
    06-tech-architecture-and-deploy.md
    07-roadmap.md
  content/
    system-design/                ← 17 modules, basics → exabyte
    ai-systems/                   ← 6 modules, data-for-AI → agentic at scale
```

## Learning path (recommended order)

1. `system-design/01-foundations` → `02-scale-ladder` (the spine of the whole site)
2. `03` DB internals → `04` DB landscape → `05` sharding → `06` replication & multi-region
3. `07` caching → `08` streaming → `09` lakehouse → `10` scaling Postgres/MySQL
4. `11` app layer → `12` reliability/cost → `13` case studies
5. `14` problem bank (practice) + `15` leadership playbook (EM/Director/Architect rounds)
6. `ai-systems/*`

## Content accuracy policy

Facts about real companies carry a source + year in the lesson's `sources:` frontmatter. Numbers age; the `/review-lesson` command flags anything older than 24 months for re-verification.
