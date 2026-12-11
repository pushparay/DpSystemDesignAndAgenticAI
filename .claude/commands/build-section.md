---
description: Build a whole section of the site (foundation | system-design | concepts | ai-systems) from the specs
argument-hint: <section>
---

Build the **$ARGUMENTS** section of ScaleAtlas.

1. Read `CLAUDE.md` fully. Then read every file in `docs/00-product/`.
2. If `$ARGUMENTS` is `foundation`:
   - Scaffold Next.js + TS strict + Tailwind v4 + velite/MDX + Pagefind + Vitest + Playwright.
   - Implement the design tokens and primitives from `03-design-system.md`.
   - Implement the MDX pipeline + directive renderers from `05-content-schema.md` (`:::visual`, `:::callout`, `:::tradeoffs`, `:::quiz`, `:::scale-ladder`, `:::compare`).
   - Implement the app shell, routes and navigation from `02-information-architecture.md`.
   - Implement `VisualPlaceholder`, `Mermaid` (themed), `ScaleSlider` (global), `ProgressTracker`.
3. Otherwise, for each lesson in `docs/content/$ARGUMENTS/` (in filename order):
   - Validate frontmatter; fix the doc if invalid.
   - List every `:::visual{id}` used. For each id with a spec in `04-interactive-components.md`, build it in `components/visuals/<id>/` with a pure `logic.ts` + unit tests.
   - Render the lesson; screenshot desktop + mobile; check reduced-motion mode.
4. Run `pnpm lint && pnpm typecheck && pnpm test && pnpm build`.
5. Tick items in `docs/00-product/07-roadmap.md`. Summarize what shipped and what's placeholder.
