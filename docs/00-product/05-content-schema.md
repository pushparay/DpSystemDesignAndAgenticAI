# Content Schema (MDX contract)

All lessons are Markdown/MDX files under `docs/content/<track>/NN-slug.md`.

## 1. Frontmatter (zod)

```ts
const Lesson = z.object({
  title: z.string(),
  slug: z.string(),                // kebab-case, unique per track
  track: z.enum(["system-design", "concepts", "ai-systems"]),
  order: z.number().int(),
  level: z.enum(["foundation", "intermediate", "advanced", "principal"]),
  minutes: z.number().int(),       // estimated reading+interaction time
  summary: z.string().max(240),
  prerequisites: z.array(z.string()).default([]),   // slugs; cross-track as "concepts/consensus", "ai-systems/llm-serving"
  visuals: z.array(z.string()).default([]),         // visual ids used
  tags: z.array(z.string()),
  sources: z.array(z.object({ title: z.string(), url: z.string().url(), year: z.number() })).default([]),
  updated: z.string(),             // ISO date
});
```

## 2. Directives (remark-directive)

| Directive | Renders | Example |
|---|---|---|
| `:::visual{id="quorum-sim" caption="..."}` | Animated component from `components/visuals/<id>` | |
| `:::callout{type="insight\|warning\|interview\|war-story"}` | Callout card | |
| `:::scale-ladder` + YAML body | Rung table that highlights the row matching the global Scale Slider | see below |
| `:::tradeoffs` + markdown table | Styled comparison table with "pick when / avoid when" | |
| `:::quiz` + YAML body | Multiple-choice with explanation; feeds spaced repetition | see below |
| `:::compare{ids="postgres,cockroachdb,spanner"}` | Embeds DB Atlas comparison | |
| ```` ```mermaid ```` | Themed Mermaid diagram (static, zoomable) | |

### scale-ladder body

```yaml
- rung: "10K users"
  users: 1e4
  arch: "Single VM: app + Postgres"
  bottleneck: "Nothing yet — ship features"
  cost: "$50/mo"
- rung: "1M users"
  users: 1e6
  ...
```

### quiz body

```yaml
- q: "Why does adding read replicas not help a write-bound Postgres?"
  options: ["...", "...", "...", "..."]
  answer: 1
  why: "..."
```

## 3. Mandatory section order (H2)

### 3a. Concept pages (`track: concepts`)

1. `## Why you're reading this` (a concrete failure story)
2. `## Where it shows up`
3. `## Who does it for you` (table with 🟢 Managed / 🟡 Configure / 🟠 Assemble / 🔴 Build and what happens behind the scenes on AWS/GCP/Azure)
4. `## How it works` (mechanics + at least one `:::visual`)
5. `## When you must build it yourself`
6. `## Where the cloud falls short`
7. `## How the giants did it`
8. `## AI & agentic angle`
9. `## Failure modes`
10. `## Interview angle`
11. `## Check yourself`
12. `## Connections` (prerequisites + "used in" links, also emitted into the concept graph)
13. `## Sources`

The `Who does it for you` table is parsed into a **ResponsibilityBadge** strip at the top of the page (component spec in 04).

### 3b. Lesson pages (`system-design`, `ai-systems`)


1. `## Learning goals`
2. `## Intuition`
3. `## Mechanics`
4. `## Scale ladder`
5. `## Trade-offs`
6. `## Failure modes`
7. `## Interview angle`
8. `## Check yourself`
9. `## Sources`

Exceptions: `00-index` files, SD `13-case-studies`, `14-problem-bank`, `15-leadership-playbook`, `16-reference-map`, `17-where-the-cloud-stops` (uses Mechanics with numbered sub-sections), `18-hyperscaler-internals` (per-company sections), `19-capstone` (numbered design-doc sections), and AI `05-ai-problem-bank` and `06-primitives-in-ai` use their own structure (documented at the top of each file). The validator allows these via an `exceptions` list in `lib/content/schema.ts`.
