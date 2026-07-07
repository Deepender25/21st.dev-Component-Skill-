# 21st.dev Component Catalog — LLM Knowledge Base

A complete, code-grounded reference for **7,559 React/TypeScript UI components** from [21st.dev](https://21st.dev), organized by 373 authors. Every component has a structured JSON description written by an LLM that read the actual `.tsx` source code.

## Quick start

### For LLMs

Read `SKILL.md` first — it's the entry point and explains the schema, how to look up components, and what each field means.

To look up a specific component:
```
descriptions/{author}/{author}__{slug}.json
```

To browse:
- `indexes/author_index.md` — all 373 authors with their components
- `indexes/tag_taxonomy.md` — top 500 tags with component samples
- `indexes/catalog_stats.json` — overall catalog statistics
- `indexes/design_systems.json` — 165 author-grouped design systems

### For humans

Browse `indexes/author_index.md` or `indexes/tag_taxonomy.md` to find components. Each component JSON includes a `url` field linking back to the original 21st.dev page (with preview image/video).

## What's inside

| Path | Purpose |
|------|---------|
| `SKILL.md` | LLM-facing entry point — schema, lookup instructions, honest disclosures |
| `DESCRIPTION_SPEC.md` | Canonical schema specification for every component JSON |
| `descriptions/{author}/*.json` | 7,559 per-component description JSONs (one per .tsx file) |
| `components/{author}/*.tsx` | 7,559 actual source code files (paths match the `source_path` field in each description JSON) |
| `indexes/catalog_stats.json` | Overall statistics — complexity distribution, top authors, top deps |
| `indexes/author_index.{json,md}` | Per-author component lists with complexity + tag breakdowns |
| `indexes/tag_taxonomy.{json,md}` | 5,492 unique tags with component counts + samples |
| `indexes/complexity_stats.json` | Distribution + sample components per complexity tier |
| `indexes/design_systems.json` | 165 author-grouped design systems with top tags |
| `source/21st-dev-components.json` | Original scraped metadata (URL, downloads, prompt) |
| `source/21st-dev-components.md` | Human-readable original catalog |
| `worklog.md` | Full agent work log — every batch's findings |

## Stats at a glance

- **7,559 components** described (100% coverage)
- **373 unique authors**
- **5,492 unique tags**
- **Complexity**: 1,735 trivial · 2,428 simple · 1,943 moderate · 1,179 complex · 278 advanced
- **Tech**: 86.5% Tailwind · 59.4% use "use client" · 40.5% shadcn/ui · 20.8% framer-motion · 1.6% three.js

## How it was built

Every description was written by an LLM (GLM-5.2) that read the actual `.tsx` source file. **No rule-based scripts generated any description text** — scripts were used only for batching, verification, and index aggregation.

The work was split into 151 batches (~50 components each), processed by parallel sub-agents over 15 waves. Every batch's findings (source bugs, duplicate variants, accessibility gaps, notable patterns) are documented in `worklog.md`.

## Honest disclosures

- Many 21st.dev "variant" entries ship byte-identical source under different filenames — descriptions flag this
- ~3% of catalog files are 17-line `useState` counter stubs shipped under rich filenames — flagged honestly
- Some source files have broken JSX (`class=` instead of `className=`) — flagged in `accessibility_notes`
- Accessibility is generally weak across the catalog — read `accessibility_notes` before production use
- License metadata is inconsistent (~64% empty, ~32% MIT) — verify before commercial use
