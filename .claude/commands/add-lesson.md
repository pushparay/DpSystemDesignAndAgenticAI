---
description: Write a new lesson doc (spec-first), then render it
argument-hint: <track> "<lesson title>"
---

Add a lesson to track `$1` titled `$2`.

1. Read `docs/00-product/05-content-schema.md` and two existing lessons in `docs/content/$1/` to match depth and tone.
2. Research: prefer primary sources (company engineering blogs, papers, official docs). Record each with year in `sources:`. Paraphrase — never paste paragraphs.
3. Write `docs/content/$1/NN-<slug>.md` with the mandatory section order:
   Learning goals → Intuition → Mechanics → Scale ladder → Trade-offs → Failure modes → Interview angle (IC / EM / Director / Architect) → Check yourself → Sources.
4. Propose at most 2 new visuals. Spec them in `docs/00-product/04-interactive-components.md` (props, states, motion, reduced-motion fallback) BEFORE building.
5. Add the lesson to the track index (`00-index.md`) and to the roadmap.
6. Build the visuals, render, screenshot, run checks.
