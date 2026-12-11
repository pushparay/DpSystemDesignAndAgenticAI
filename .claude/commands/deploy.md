---
description: Run all checks and deploy to Vercel
---

1. `pnpm install --frozen-lockfile`
2. `pnpm lint && pnpm typecheck && pnpm test && pnpm build && pnpm e2e`
3. Run Lighthouse CI on `/`, one lesson page, `/compare/databases`. Budgets: Perf ≥ 90, A11y ≥ 95, CLS < 0.05.
4. If all pass: `vercel deploy --prod` (requires `VERCEL_TOKEN`). Otherwise stop and report the failing check.
5. Post the URL and a changelog (from git log since last tag); create a git tag `vYYYY.MM.DD`.
