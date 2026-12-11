# CLAUDE.md — Rules for building ScaleAtlas

You are implementing ScaleAtlas, an interactive system-design learning website. **The specs in `docs/` are the source of truth.** Never invent features, pages or visuals that are not in a spec. If something is missing, write the spec first (in `docs/`), then implement.

## 0. Golden workflow (always)

1. **Read** the relevant spec(s): `docs/00-product/*` for UI/infra, `docs/content/**` for lessons.
2. **Plan** in a short checklist (files to create/change).
3. **Doc first:** if the change isn't specified, add/update the spec in `docs/` and show the diff.
4. **Implement** in small commits. One lesson or one component per commit.
5. **Verify:** `pnpm lint && pnpm typecheck && pnpm test && pnpm build`. Open the page with Playwright and screenshot desktop (1440px) and mobile (390px).
6. **Update** `docs/00-product/07-roadmap.md` checkboxes.

## 1. Stack (fixed — don't swap without a spec change)

- **Framework:** Next.js (App Router, latest stable) + TypeScript strict. Static export where possible.
- **Content:** MDX via `@next/mdx` or Contentlayer-equivalent (`velite` preferred). Lessons live as `.md` in `docs/content/**` and are **compiled directly** — the docs ARE the content. Do not copy content into `app/`.
- **Styling:** Tailwind CSS v4 with CSS variables from `docs/00-product/03-design-system.md`. No other CSS frameworks.
- **Motion:** `motion` (Framer Motion) for UI; SVG + `motion` for diagrams; `d3-*` modules only for math (scales, force) — never let d3 own the DOM.
- **Diagrams:** ` ```mermaid ` blocks render via a client `Mermaid` component with the ScaleAtlas theme. Blocks marked `:::visual{id="..."}` render bespoke animated React components from `components/visuals/`.
- **Search:** Pagefind (static).
- **Progress:** localStorage (wrapped in try/catch), optional Supabase sync later (spec in roadmap).
- **Deploy:** Vercel (preview per PR, production on `main`). Cloudflare Pages as fallback.

## 2. Directory contract

```
app/                      routes (/, /learn/[track]/[slug], /practice, /compare/databases, /glossary, /map, /cloud)
components/ui/            design-system primitives (Button, Card, Pill, Tabs, Callout, Kbd)
components/visuals/       one folder per visual id, e.g. visuals/quorum-sim/
components/mdx/           MDX element mappings + directive renderers
lib/content/              loaders, frontmatter zod schema, TOC builder
docs/                     specs + content (source of truth)
tests/                    vitest unit + playwright e2e
```

## 3. Content rules

- Frontmatter must validate against the zod schema in `docs/00-product/05-content-schema.md`. Build fails otherwise.
- Every lesson has: **Learning goals → Intuition → Mechanics → Scale ladder (how it changes at 10K/1M/100M/1B users & GB/TB/PB/EB) → Trade-offs table → Failure modes → Interview angle → Check yourself (quiz) → Sources**.
- Every **concept** page (`docs/content/concepts/`) follows 05-content-schema §3a: Why → Where → **Who does it for you** (🟢/🟡/🟠/🔴 per cloud) → How it works → When you must build it → Where the cloud falls short → How the giants did it → **AI & agentic angle** → Failure modes → Interview → Check yourself → Connections → Sources.
- Cross-links come from `docs/00-product/08-concept-graph.md`. When you add a page, add its nodes/edges there; the build validates the graph.
- Every `:::visual{id}` referenced in a lesson must exist in `components/visuals/` before the lesson ships. If it doesn't exist, render the `VisualPlaceholder` (shows the spec text) and add a roadmap item.
- Never paste long quotes from company blogs. Paraphrase; link the source.
- Numbers about real companies: include `(source, year)` inline or in `sources:`.

## 4. Visual & interaction rules

- Follow `docs/00-product/04-interactive-components.md` exactly for props, states and motion.
- Respect `prefers-reduced-motion`: every animation has a static fallback and a "step" button.
- Every simulation is **deterministic** given a seed (so screenshots/tests are stable).
- All visuals are keyboard operable; sliders have labels and live-region announcements.
- Performance budget: lesson page JS ≤ 180 KB gz on first load; visuals lazy-load on viewport entry.

## 5. Design rules (Wise-inspired, not a Wise clone)

- Use tokens only (`--sa-*`). No raw hex in components.
- Do **not** use the Wise logo, the name "Wise", the Wise Sans font file, or the flag mark. We borrow the *feel*: warm off-white canvas, near-black ink, one bright lime accent, deep forest green surfaces, huge confident headings, rounded pill buttons.
- Accent green is for primary actions and "current step" highlights only — never for body text on white.

## 6. Code quality

- TypeScript strict, no `any`. ESLint + Prettier. Components < 250 lines; split otherwise.
- Unit tests for every simulation's pure logic (`lib/sim/*`). Playwright smoke test per route.
- No secrets in repo. Env vars documented in `docs/00-product/06-tech-architecture-and-deploy.md`.

## 7. When unsure

Stop and write the question + two options into `docs/00-product/07-roadmap.md` under "Open questions", pick the safer option, and continue.
