---
description: Spec and build one animated/interactive visual for a lesson
argument-hint: <lesson-path> <visual-id>
---

Create visual `$2` for lesson `$1`.

1. If `$2` is not specced in `docs/00-product/04-interactive-components.md`, write the spec there first: purpose (one sentence: what insight should click), inputs/controls, states, animation timeline, reduced-motion fallback, a11y, test cases.
2. Put pure logic in `components/visuals/$2/logic.ts` (deterministic, seedable). Unit-test it.
3. Build `components/visuals/$2/index.tsx` with SVG + `motion`. Use only design tokens.
4. Insert `:::visual{id="$2"}` in the lesson at the point where the insight is introduced, with a one-line caption.
5. Screenshot at 1440px and 390px, and in reduced-motion mode. Fix overflow.
