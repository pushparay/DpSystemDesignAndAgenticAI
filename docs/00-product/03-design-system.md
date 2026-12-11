# Design System — "Wise-inspired"

Goal: the calm confidence of wise.com — warm off-white canvas, near-black ink, one bright lime accent, deep forest-green feature surfaces, big heavy headings, rounded pills — applied to a technical learning product. **Inspired by, never copied:** no Wise logo, name, proprietary font file or flag mark.

Reference palette observed on wise.com (public style references): bright lime `#9FE870`, forest green `#163300`, near-black ink `#0E0F0C`, warm cream canvas `#FFFBF5`.

## 1. Tokens

```css
:root {
  /* Brand */
  --sa-lime-50:  #F0FCE4;
  --sa-lime-100: #E2F6D5;
  --sa-lime-200: #C5EDAB;
  --sa-lime-400: #9FE870;   /* primary accent — CTAs, active step, slider thumb */
  --sa-lime-300: #CDFFAD;   /* hover/pressed lighter */
  --sa-forest-900: #0C1D00;
  --sa-forest-800: #163300; /* feature surfaces, dark sections, link text */
  --sa-forest-600: #2F5711;

  /* Neutrals */
  --sa-canvas: #FFFBF5;     /* page background (warm) */
  --sa-surface: #FFFFFF;    /* cards */
  --sa-surface-muted: #E8EBE6;
  --sa-ink: #0E0F0C;        /* body text */
  --sa-ink-2: #454745;      /* secondary text */
  --sa-ink-3: #868685;      /* muted */
  --sa-line: #D9DCD6;

  /* Semantic */
  --sa-positive: #054D28;
  --sa-warning:  #FFD11A;
  --sa-danger:   #D03238;
  --sa-info:     #38C8FF;
  --sa-accent-orange: #FFC091;

  /* Data-viz (categorical; validated for contrast on canvas) */
  --sa-viz-1: #163300; --sa-viz-2: #9FE870; --sa-viz-3: #38C8FF;
  --sa-viz-4: #FFC091; --sa-viz-5: #8A6FDF; --sa-viz-6: #D03238;

  /* Shape */
  --sa-radius-sm: 8px; --sa-radius-md: 16px; --sa-radius-lg: 24px; --sa-radius-pill: 9999px;
  --sa-shadow-card: 0 1px 2px rgb(14 15 12 / .06), 0 8px 24px rgb(14 15 12 / .06);

  /* Spacing: 4px base */
  --sa-space-1: 4px; --sa-space-2: 8px; --sa-space-3: 12px; --sa-space-4: 16px;
  --sa-space-6: 24px; --sa-space-8: 32px; --sa-space-12: 48px; --sa-space-16: 64px; --sa-space-24: 96px;
}

[data-theme="dark"] {
  --sa-canvas: #0C1D00; --sa-surface: #163300; --sa-surface-muted: #2F5711;
  --sa-ink: #FFFBF5; --sa-ink-2: #D9E5CF; --sa-ink-3: #A3B396; --sa-line: #2F5711;
  /* lime stays exactly the same */
}
```

Rules:
- Lime `--sa-lime-400` = primary buttons (ink text on lime), active diagram node, slider thumb, progress fill. **Never** lime text on white.
- Forest surfaces for hero bands, "Key insight" callouts, the Scale Slider rail.
- Body text always `--sa-ink` on canvas/surface (contrast ≥ 12:1).

## 2. Typography

- **Display:** `Inter Display` (or `Inter` with `font-variation-settings`) weight 800–900, tight tracking `-0.03em`. Optional licensed alternative: any heavy grotesk. Never ship Wise Sans.
- **Body:** `Inter` 400/500/600, 17px/1.65 on lessons.
- **Code / numbers:** `JetBrains Mono` 14px. Tabular numerals (`font-variant-numeric: tabular-nums`) for all metrics.

| Token | Size / line / weight | Use |
|---|---|---|
| display-xl | 88/88/900 (clamp 48→88) | Home hero |
| display-l | 56/60/900 | Track headers |
| h1 | 40/44/800 | Lesson title |
| h2 | 28/34/700 | Section |
| h3 | 21/28/650 | Sub-section |
| body | 17/28/400 | Lesson text |
| small | 14/20/500 | Captions, table text |

## 3. Components (primitives)

- **Button** — pill radius; `primary` (lime bg, ink text), `secondary` (forest bg, cream text), `ghost` (ink text, line border). Height 48 (lg) / 40 (md). Press: scale .98, 120ms.
- **Card** — surface, radius-lg, shadow-card, padding 24. Hover lifts 2px (desktop only).
- **Pill/Tag** — lime-100 bg, forest-800 text, 12px 600.
- **Callout** variants: `insight` (forest bg, cream text, lime icon), `warning` (warning-tint), `interview` (lime-50 bg, forest border-left 4px), `war-story` (orange tint).
- **Tabs** — pill segmented control; active = ink bg + cream text.
- **Table** — sticky header, zebra with surface-muted at 40%, sortable columns with arrow icons.
- **Kbd**, **Tooltip/HoverCard** (glossary), **ProgressRing** (lime on line).

## 4. Motion

- Easing: `cubic-bezier(.2,.8,.2,1)` ("wise-out"). Durations: 120 (press), 240 (UI), 600–1200 (diagram transitions).
- Diagrams animate **meaningfully**: packets travel along edges, nodes split when sharding, replicas pulse on write. No decorative looping motion.
- Page transitions: fade+8px rise, 240ms.
- `prefers-reduced-motion`: replace movement with opacity crossfades; simulations become step-through with a "Next step" button.

## 5. Layout

- Max content width 720px for prose; visuals break out to 1080px ("wide") or full-bleed.
- Desktop lesson grid: 260 / 1fr (max 1080) / 280.
- Mobile: single column; TOC + slider in a bottom sheet.

## 6. Iconography & illustration

- Lucide icons, 1.75 stroke.
- Architecture diagram glyphs (custom SVG set in `components/visuals/glyphs/`): client, CDN, LB, service, queue, topic, cache, DB-primary, DB-replica, shard, object store, warehouse, vector index, LLM, agent, region boundary, AZ boundary. Flat, 2px forest stroke, lime fill for "active".
