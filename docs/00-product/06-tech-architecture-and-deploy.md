# Technical Architecture & Deployment

## Build pipeline

```mermaid
flowchart LR
  A[docs/content/**/*.md] --> B[velite: parse + zod validate]
  B --> C[remark-directive / remark-gfm / rehype-slug / shiki]
  C --> D[MDX components map]
  D --> E[Next.js static pages]
  E --> F[Pagefind index]
  F --> G[Vercel CDN]
```

- **Static first.** Every lesson, the DB Atlas and the Problem Bank are statically generated. Only Practice "Mock room" whiteboard is client-heavy (lazy-loaded tldraw or Excalidraw embed).
- **Data files:** `data/databases.yaml` (DB Atlas), `data/problems.yaml` (Problem Bank index), `data/glossary.yaml` (generated). All zod-validated at build.

## Packages (pin at scaffold time to latest stable)

next, react, typescript, tailwindcss, velite, remark-directive, remark-gfm, rehype-slug, rehype-autolink-headings, shiki, mermaid, motion, d3-scale, d3-force, d3-shape, pagefind, zod, vitest, @playwright/test, @vercel/analytics, tldraw (practice only).

## Environment variables

| Var | Where | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | all | canonical URLs |
| `VERCEL_TOKEN` | CI only | deploy |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | v2 | optional progress sync |

## CI (GitHub Actions)

1. install → lint → typecheck → vitest → build → playwright (chromium) → lighthouse-ci (budgets in `lighthouserc.json`).
2. Preview deploy per PR (Vercel GitHub integration).
3. Weekly scheduled job: link checker over `sources:` URLs; opens an issue for 404s.

## Performance

- Visuals are `dynamic(() => import(...), { ssr: false })` with an SVG poster as fallback.
- Mermaid loaded only on pages that contain a mermaid block.
- Fonts self-hosted, `font-display: swap`, subset Latin.
