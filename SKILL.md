# 21st.dev Component Catalog — LLM Knowledge Base

> **A complete, code-grounded reference for 7,559 React/TypeScript UI components scraped from [21st.dev](https://21st.dev), organized by 373 authors.**
>
> Built so that any LLM can look up any UI component in the catalog and get a thorough, code-accurate description of what it does, its design language, when to use it, its dependencies, complexity, accessibility posture, and tags — without having to read the source code itself.

---

## What this is

This knowledge base is a structured, LLM-consumable reference covering **every publicly-listed component on 21st.dev** (scraped 2026-07-05). For each component, an LLM read the actual `.tsx` source code and wrote a structured JSON description covering:

- **`what_it_does`** — what the component renders and how it behaves (grounded in the actual code, never the filename or marketing prompt)
- **`design_language`** — concrete visual style references (e.g. "glassmorphism with backdrop-blur over aurora gradient", "Swiss-minimal flat with hairline borders")
- **`aesthetic`** — vibe tag (e.g. "cyberpunk dashboard", "editorial portfolio", "SaaS marketing hero")
- **`components_breakdown`** — every named export / major subcomponent with a one-line role
- **`key_features`** — concrete features (animation type, responsiveness, dark mode, lazy loading, etc.)
- **`interactions`** — user interactions and the response (hover, click, drag, scroll, focus)
- **`when_to_use`** — 3-5 concrete use cases where the component shines
- **`when_not_to_use`** — 2-3 cases where it would be a poor fit (including honest notes about source-vs-filename mismatches)
- **`accessibility_notes`** — semantic HTML usage, ARIA, keyboard support, color contrast concerns (honest about gaps)
- **`customization_guide`** — what's easily tweakable vs. what would require restructuring
- **`dependencies`** — runtime + peer deps, extracted from actual `import` statements
- **5 boolean flags** — `uses_client_directive`, `uses_tailwind`, `uses_shadcn_ui`, `uses_framer_motion`, `uses_three_js`
- **`complexity`** — one of `trivial`, `simple`, `moderate`, `complex`, `advanced`
- **`lines_of_code`**
- **`tags`** — 8–15 lowercase kebab-case tags covering component type, interaction style, visual style, domain, tech, framework
- **`similar_components`** — cross-references to related components in the catalog

---

## Catalog at a glance

| Metric | Value |
|--------|-------|
| Total components described | **7,559** |
| Unique authors | **373** |
| Unique tags | **5,492** |
| Total source LOC described | ~1,500,000+ |
| Coverage | **100%** (every .tsx file in the scraped catalog) |

### Complexity distribution

| Tier | Count | Description |
|------|-------|-------------|
| `trivial` | 1,735 | <30 LOC, no state, no animation |
| `simple` | 2,428 | 30–80 LOC, maybe local state, minimal animation |
| `moderate` | 1,943 | 80–200 LOC, multiple subcomponents, animations |
| `complex` | 1,179 | 200–500 LOC, state machines, async, layout logic |
| `advanced` | 278 | 500+ LOC OR heavy 3D / WebGL / Canvas / physics |

### Tech stack signals (across all 7,559 components)

| Flag | Count | % |
|------|-------|---|
| `uses_tailwind` | 6,540 | 86.5% |
| `uses_client_directive` | 4,491 | 59.4% |
| `uses_shadcn_ui` | 3,065 | 40.5% |
| `uses_framer_motion` | 1,570 | 20.8% |
| `uses_three_js` | 119 | 1.6% |

### Top runtime dependencies (most-used libraries)

| Library | Components using it |
|---------|--------------------|
| `lucide-react` | 2,055 |
| `framer-motion` | 1,167 |
| `class-variance-authority` | 808 |
| `clsx` | 511 |
| `motion` (motion/react) | 420 |
| `tailwind-merge` | 399 |
| `@heroui/react` | 324 |
| `@ark-ui/react` | 321 |
| `next` | 211 |
| `@radix-ui/react-slot` | 206 |
| `react-aria-components` | 129 |
| `@base-ui/react` | 120 |
| `three` | 106 |
| `gsap` | 76 |
| `recharts` | 69 |

### Top authors (by component count)

| Author | Components | Notable for |
|--------|-----------|-------------|
| `originui` | 424 | Radix-based shadcn-style primitives with many variant subpaths |
| `hero_ui` | 372 | HeroUI v3 wrappers + compound primitives |
| `anubra266` | 312 | Ark UI primitive demos |
| `ruixen.ui` | 312 | Marketing blocks + custom shaders |
| `sean0205` | 294 | CVA-driven enterprise UI primitives |
| `ravikatiyar162` | 246 | Cards, heroes, dashboards with heavy framer-motion |
| `ShadcnStudio` | 210 | shadcn variant showcases |
| `shadcn` | 197 | The canonical shadcn/ui library |
| `shugar` | 182 | Vercel/Geist-inspired design system |
| `larsen66` | 174 | Mixed marketing + HeroUI re-exports |
| `designali-in` | 162 | Shader backgrounds + headers |
| `prebuiltui` | 152 | Tailwind-only marketing blocks |
| `coss.com` | 151 | Base UI design system |
| `dhileepkumargm` | 128 | Heavy WebGL/Three.js shader heroes |
| `aceternity` | 84 | Famous motion-rich UI library |

---

## How an LLM should use this knowledge base

### Quick lookups

If a user asks "what does component X do?" or "find me a component for Y", use this procedure:

1. **Direct lookup** — If you know the component's `author/name` or its slug, read:
   ```
   descriptions/{author}/{author}__{slug}.json
   ```
   The `__` separator handles components nested in subpaths. For example, `components/shadcn/button/button-group.tsx` becomes `descriptions/shadcn/shadcn__button__button-group.json`.

2. **Browse by author** — Read `indexes/author_index.md` (or `.json` for machine consumption) to see all components by a specific author.

3. **Browse by tag** — Read `indexes/tag_taxonomy.md` (or `.json`) to find components matching a specific tag. Tags cover component type (`card`, `button`, `hero`, `navbar`), visual style (`glassmorphism`, `aurora`, `spotlight`, `brutalist`), interaction style (`hover-animation`, `scroll-animation`), domain (`auth`, `pricing`, `dashboard`), tech (`framer-motion`, `three-js`, `spline`), and framework (`shadcn`, `magicui`).

4. **Find similar components** — Each component JSON has a `similar_components` field listing related `author/slug` references.

5. **Filter by complexity** — Read `indexes/complexity_stats.json` for the distribution and sample components per tier.

### Recommended prompting patterns

When responding to user queries, you can confidently:

- **Recommend specific components** by name and author, citing their `what_it_does` and `when_to_use` fields.
- **Compare components** by reading multiple JSON files and contrasting their `design_language`, `accessibility_notes`, and `complexity`.
- **Identify tech stack fit** by checking `dependencies.runtime` and the boolean flags — e.g. "this component requires `framer-motion` and Three.js, so it's a poor fit for a server-only Next.js page."
- **Warn about accessibility gaps** by reading `accessibility_notes` — many components are drag-only or hover-only and lack keyboard equivalents; this is honestly documented per component.
- **Flag filename vs. code mismatches** — many variant files on 21st.dev ship identical source code under different filenames. The descriptions honestly note this (e.g. "Filename suggests 'auto-growing-textarea' but the actual code is the bare shadcn Textarea primitive").

### What you should NOT do

- **Do not invent features from filenames or marketing prompts.** Always defer to the `what_it_does` field, which is grounded in actual code reading.
- **Do not assume variant filenames imply variant code.** Many 21st.dev variant pages ship the same source under different slugs — the descriptions explicitly flag this.
- **Do not skip the `when_not_to_use` field.** It contains honest caveats including missing `"use client"` directives, source bugs, external CSS dependencies, and broken JSX.
- **Do not assume accessibility is good.** Many components are drag-only, hover-only, or use `div` with `onClick` instead of `<button>`. Read `accessibility_notes` before recommending.

---

## File layout

```
21st-dev-components-described/
├── SKILL.md                         ← This file (LLM entry point)
├── DESCRIPTION_SPEC.md              ← Schema specification for every component JSON
├── README.md                        ← Quick start for humans
├── indexes/
│   ├── catalog_stats.json           ← Overall catalog statistics
│   ├── author_index.json            ← Per-author component lists with stats
│   ├── author_index.md              ← Human-readable author index
│   ├── tag_taxonomy.json            ← All 5,492 tags with component lists
│   ├── tag_taxonomy.md              ← Human-readable tag taxonomy (top 500 tags)
│   ├── complexity_stats.json        ← Distribution + samples per complexity tier
│   └── design_systems.json          ← 165 author-grouped design systems with top tags
├── descriptions/
│   ├── 0xUrvish/
│   │   ├── 0xUrvish__bucket.json
│   │   ├── 0xUrvish__expandable-gallery.json
│   │   └── ... (21 files)
│   ├── 21stdev/
│   │   └── ... (68 files)
│   ├── aceternity/
│   │   └── ... (84 files)
│   ├── ... (373 author directories total)
│   └── shadcn/
│       └── ... (197 files)
├── components/                      ← The actual .tsx source files (7,559 total)
│   ├── 0xUrvish/
│   │   ├── bucket.tsx
│   │   ├── expandable-gallery.tsx
│   │   └── ...
│   ├── shadcn/
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   └── ...
│   └── ... (373 author folders, paths match the `source_path` field in each description JSON)
├── source/
│   ├── 21st-dev-components.json     ← Original scraped metadata (URL, downloads, prompt, etc.)
│   └── 21st-dev-components.md       ← Human-readable original catalog
└── worklog.md                       ← Full agent work log (every batch's findings)
```

### How descriptions map to source code

Every description JSON has a `source_path` field (e.g. `components/shadcn/button.tsx`). The actual `.tsx` file lives at that exact path relative to the zip root, so an LLM can:

1. Read the description JSON for a component → understand what it does
2. Open the corresponding `.tsx` file at `source_path` → verify, extend, or rewrite the description
3. Cross-reference both when answering user questions about implementation details

---

## JSON schema for one component description

```json
{
  "uid": "shadcn/components/shadcn/button",
  "name": "Button",
  "slug": "button",
  "author": "shadcn",
  "source_path": "components/shadcn/button.tsx",
  "url": "https://21st.dev/@shadcn/components/button",
  "preview_url": "https://cdn.21st.dev/user_shadcn/button.png",
  "video_url": null,
  "license": "mit",
  "registry": "ui",
  "downloads": 42342,
  "likes": 1,
  "bookmarks": 34,
  "created_at": "2024-10-09T15:23:37.415379",
  "original_prompt": "Displays a button or a component that looks like a button.",

  "what_it_does": "Renders a polymorphic button primitive built on Radix Slot with class-variance-authority. Supports six variants (default, destructive, outline, secondary, ghost, link) and four sizes (default, sm, lg, icon). The `asChild` prop forwards props to a single child element instead of rendering a <button>.",
  "design_language": "Canonical shadcn/ui — neutral zinc palette, hairline 1px borders, subtle 0.5px ring offset for focus states, rounded-md corners. Variant-driven styling with semantic tokens (background, foreground, primary, destructive) wired to CSS variables for theming.",
  "aesthetic": "Linear / Vercel-style minimal SaaS — restrained, professional, framework-agnostic.",
  "components_breakdown": [
    "buttonVariants: cva variant map (variant × size) exported for reuse in other primitives",
    "Button: forwardRef polymorphic button with asChild prop"
  ],
  "key_features": [
    "Six variants via cva: default, destructive, outline, secondary, ghost, link",
    "Four sizes: default, sm, lg, icon",
    "Polymorphic via asChild + Radix Slot",
    "Forwarded ref + spread props",
    "Tailwind tokens wired to CSS variables for dark mode",
    "Disabled state with cursor-not-allowed and opacity-50"
  ],
  "interactions": [
    "Hover: variant-specific background shift",
    "Focus-visible: 2px ring with 2px offset",
    "Disabled: cursor-not-allowed, opacity-50, pointer-events-none"
  ],
  "when_to_use": [
    "Primary CTAs in any shadcn-based app",
    "As a polymorphic base for icon buttons, link buttons, or split buttons (via asChild)",
    "Anywhere you need a button primitive that respects CSS-variable theming out of the box",
    "Form submit buttons with consistent disabled/loading states"
  ],
  "when_not_to_use": [
    "Heavy animation / micro-interaction buttons — Button has no built-in motion",
    "Apps not using Tailwind or CSS-variable theming — the variant classes are tightly coupled to tokens"
  ],
  "accessibility_notes": "Native <button> element with proper disabled attribute. Focus-visible ring is 2px with 2px offset (meets WCAG 2.2). No aria-busy state for loading — consumers must add it.",
  "customization_guide": "Easiest: change variants/sizes via cva — edit buttonVariants to add new ones. Theme colors via CSS variables (--) in globals.css. Restructuring needed if you want built-in loading spinner or icon prefixes — wrap Button in your own component.",
  "dependencies": {
    "runtime": ["@radix-ui/react-slot", "class-variance-authority"],
    "peer": ["react", "react-dom"]
  },
  "uses_client_directive": false,
  "uses_tailwind": true,
  "uses_shadcn_ui": true,
  "uses_framer_motion": false,
  "uses_three_js": false,
  "complexity": "simple",
  "lines_of_code": 53,
  "tags": [
    "button", "primitive", "shadcn", "radix", "cva", "polymorphic",
    "accessible", "themed", "forms", "cta"
  ],
  "similar_components": [
    "originui/button",
    "shadcn/button-group",
    "shugar/button-1"
  ]
}
```

---

## Honest disclosures (read before relying on any description)

1. **Variant vs. source-code mismatch**: Many 21st.dev catalog entries are "variant pages" — the URL/preview shows a specific use case (e.g. "loading button", "icon-only button"), but the actual `.tsx` file shipped is byte-identical to the parent primitive. Each description honestly notes this in `what_it_does` and `when_not_to_use`, so you don't promise the user a feature the code doesn't deliver.

2. **Placeholder stubs**: ~3% of the catalog is 17-line `useState` counter demos shipped under rich filenames. Descriptions of these explicitly say so — do not infer features from the slug.

3. **Broken source files**: A handful of files use HTML `class=` instead of JSX `className=` (won't compile), reference undefined CSS classes, or have TypeScript errors. These are flagged in `accessibility_notes` / `when_not_to_use` rather than silently fixed.

4. **External CSS / external lib dependencies**: Some components depend on external stylesheets (BEM classes, CSS modules) or runtime-loaded CDN libraries (Three.js r128, Zdog, GSAP from jsdelivr). These are noted in `customization_guide` and `dependencies`.

5. **Accessibility is generally weak across the catalog**: Many components use `div` with `onClick`, lack `aria-expanded` / `aria-selected`, have no keyboard equivalents for drag interactions, and don't respect `prefers-reduced-motion`. Read `accessibility_notes` per component before recommending for production use.

6. **License metadata is inconsistent**: ~64% of components have empty license fields in the original scraped metadata; ~32% are MIT. Treat the `license` field as advisory and verify before commercial use.

---

## Original metadata

The original scraped metadata (URL, downloads, likes, bookmarks, created_at, original_prompt, code_url, preview_url, video_url) is preserved in every component JSON. The full original catalog is also available at:
- `source/21st-dev-components.json` — full scraped metadata
- `source/21st-dev-components.md` — human-readable original catalog

---

## Generation methodology

Every description was written by an LLM (GLM-5.2) that:
1. Read the actual `.tsx` source file at the path given in `source_path`
2. Inspected imports to extract `dependencies.runtime`
3. Set boolean flags by code inspection (not filename)
4. Assigned complexity per LOC + tech thresholds
5. Wrote 8–15 lowercase kebab-case tags grounded in actual code

**No rule-based scripts generated any description text.** Scripts were used only for:
- Splitting the 7,559 components into 151 batches
- Verifying which batches were complete
- Aggregating final tag/author/complexity indexes

Full agent work log: `worklog.md` (every batch's findings, including source-code observations, bugs flagged, and per-author patterns).

---

## Contact / provenance

- **Source**: [21st.dev](https://21st.dev) — public component registry, scraped 2026-07-05
- **Total components indexed**: 7,559 across 373 authors
- **Descriptions generated**: 2026-07-07 by Super Z (GLM-5.2) using parallel sub-agents
- **Coverage**: 100% — every `.tsx` file in the scraped catalog has a corresponding JSON description
