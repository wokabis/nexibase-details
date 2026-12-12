# NexiBase Architecture Research — Markdown Bundle

A plain-Markdown archive of the **NexiBase Architecture Atlas**, the independent deep-research site covering the [`nexibase/nexibase`](https://github.com/nexibase/nexibase) plugin-based CMS, together with new research written for this bundle.

- **Source site:** <https://nexibase-architecture-atl-mtac.arcada.app> (six pages: Architecture, Plugins, Data Model, Design System, Agnostic Refactor, White-Label & Ship)
- **Recovered database:** `/research.json` — 196 records in 12 collections, created 2026-11-09
- **Upstream reference:** `nexibase/nexibase@f130490` (2026-10-26), version `0.35.2`, MIT
- **Bundle built:** 2026-12-07

## What is in the bundle

| File | Contents |
|---|---|
| `README.md` | This index: contents, provenance legend, headline numbers. |
| `00-provenance-and-method.md` | How the content was recovered, how it was regenerated, and a claim-by-claim verification matrix. |
| `01-architecture-deep-dive.md` | The stack, the six-layer request path, the 19 domain engines, the 17 generated artifacts and the 10 end-to-end flows. |
| `02-plugin-system.md` | The plugin contract file by file, the bundled inventory, and a from-scratch plugin walkthrough. |
| `03-data-model.md` | Schema merge mechanics, all 24 models with fields, and a migration strategy for forks. |
| `04-design-system.md` | Themes, layouts and widgets: the three places brand lives, with the exact token and metadata contracts. |
| `05-agnostic-refactor.md` | The 12 findings and 13 recommendations, plus a dependency-aware sequencing plan. |
| `06-clone-modify-extend.md` | Clone, run locally, modify safely, and extend with a plugin, widget, theme or locale. |
| `07-white-label-and-ship.md` | The 21 white-label tasks, the risk register, compliance and deployment. |
| `08-more-agnostic-suggestions.md` | Sixteen further vendor-neutral seams beyond R01–R13, with sketches and trade-offs. |
| `SOURCES.md` | Every URL, repository path and commit used, with access dates. |
| `data/research.json` | The Atlas research database exactly as served by the site (148,938 bytes). |
| `data/csv/*.csv` | The same 12 collections as flat CSV for spreadsheet use. |
| `data/rendered/*.txt` | The rendered text of the six Atlas pages, captured with a headless browser. |
| `data/manifest.json` | Collection counts, SHA-256 checksums and capture timestamps. |

## Headline numbers

| Measure | Value | Where it comes from |
|---|---|---|
| Records recovered | 196 | Atlas `/research.json` |
| Prisma models | 24 | `prisma/schema.base.prisma` at `f130490` |
| Generated artifacts | 17 | collection `codegen` |
| Plugin folders | 5 | `src/plugins/` (1 is a submodule) |
| Domain engines | 19 | collection `layers`, ordinals 10–25 |
| Findings / recommendations | 12 / 13 | collections `findings`, `recs` |
| White-label tasks | 21 | collection `whitelabel` |
| Runbook steps | 21 | collection `runbook` |
| Risks | 12 | collection `risks` |

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

## Reading order

1. Start with `00-provenance-and-method.md` if you need to know what is original and what is new.
2. `01`–`04` are the architecture reference: read them in order for the full mental model.
3. `05` and `08` are the strategy layer: what to change, in what order, and why.
4. `06` and `07` are the operating manual: clone, modify, extend, rebrand, ship.

## Rebuilding this bundle

The bundle is generated, not hand-edited. From the workspace root:

```bash
python3 build/recover_site.py     # crawl the Atlas, download /research.json, capture rendered pages
python3 build/verify_repo.py      # clone nexibase/nexibase and extract file/line evidence
python3 build/make_bundle.py      # emit Markdown, CSV, manifest, and the ZIP
```

## Licence and attribution

NexiBase itself is MIT-licensed (Copyright © 2026 Nexibase); the licence text is reproduced in `SOURCES.md`. The Atlas research database is reproduced here as recovered source material with full attribution. The regenerated sections are original work prepared for this bundle on 2026-12-07.
