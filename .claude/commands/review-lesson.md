---
description: Review a lesson for depth, accuracy, freshness and interview usefulness
argument-hint: <lesson-path>
---

Review `$ARGUMENTS` as a skeptical principal engineer. Do not rewrite it wholesale; output a findings list, then apply fixes.

Check:
1. **Structure:** all mandatory sections present and in order.
2. **Depth:** does Mechanics explain *why* (data structures, protocols, failure behaviour), not just *what*?
3. **Scale ladder:** concrete numbers at each rung (QPS, storage, node counts, cost order-of-magnitude). Arithmetic correct? Recompute with code.
4. **Trade-offs:** at least 3 real alternatives with when-to-pick and when-not-to.
5. **Accuracy & freshness:** every company/product claim has a source with year. Flag sources > 24 months old; re-verify with web search; update or mark `verify:`.
6. **Interview angle:** has distinct prompts for IC, EM, Director, Architect.
7. **Visuals:** each `:::visual` id exists or has a spec.
8. **Copyright:** no long verbatim passages from sources.

Write findings to the bottom of the file under `<!-- review: YYYY-MM-DD -->` and fix what you can.
