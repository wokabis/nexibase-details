# SOURCES

All sources consulted for this bundle, with access dates (2026-12-07) and the section each grounded. The Atlas itself cites no per-record sources (`source_url` is `null` on all 196 records), which is why the citation layer below is necessary.

## Primary sources

| Source | URL | Accessed | What it grounded |
|---|---|---|---|
| NexiBase Architecture Atlas — deployed site | https://nexibase-architecture-atl-mtac.arcada.app | 2026-12-07 | The six-page research site named in the task attachment; source of the page ledes and section structure. |
| Atlas research database (`/research.json`) | https://nexibase-architecture-atl-mtac.arcada.app/research.json | 2026-12-07 | The site's complete content store: 196 records in 12 collections. Reproduced byte-for-byte in `data/research.json`. |
| Atlas application bundle (`/assets/index-CR0MqvEq.js`) | https://nexibase-architecture-atl-mtac.arcada.app/assets/index-CR0MqvEq.js | 2026-12-07 | 512,181 bytes; used to recover the six page ledes, the navigation labels and the `fetch("/research.json")` call. |
| `nexibase/nexibase` repository | https://github.com/nexibase/nexibase | 2026-12-07 | Upstream project. Cloned at commit `f130490`; every REGENERATED block cites paths and line numbers from this tree. |
| GitHub REST API — repository metadata | https://api.github.com/repos/nexibase/nexibase | 2026-12-07 | Stars, forks, size, licence and default branch. Matches the Atlas `facts` #999 snapshot (`fetchedAt: 2026-12-07T18:27:13Z`). |

## Repository paths cited

All paths are relative to the repository root at commit `f13049069534d5ed5130098e99973b6042a50f26` (`2026-10-26T10:18:44+09:00`). Line numbers refer to that commit and will drift on upstream merges.

| Path | What it evidences | Used in |
|---|---|---|
| `package.json` | Versions, scripts, dependency ranges | `build/repo-facts.json` → `package` |
| `scripts/scan-plugins.js` | Regex metadata parsing (L39, L43), `new Function` (L138, L687), schema merge (L560–612) | §3.1, §2.3, §2.6 |
| `scripts/scan-layouts.js` | Layout component map generation (83 lines) | §4.3 |
| `scripts/scan-themes.js` | Theme copy and manifest generation (84 lines) | §4.2 |
| `src/proxy.ts` | Prisma import (L5), install state (L24–27), internal HTTP fetch (L112) | §1.6, §2.5 |
| `src/lib/auth-options.ts` | Providers (Google, Naver, Kakao, Credentials), dangerous linking (L72/79/86), JWT strategy (L217) | §5.1 F04, §7.1 |
| `src/lib/site-settings.ts` | `site_locale` fallback to `'ko'` (L31, L49) | §5.1 F05 |
| `prisma/schema.base.prisma` | 24 models; `@@fulltext([title, content])` (L331) | §3.2 |
| `src/plugins/polls/**` | Reference plugin layout, `plugin.ts`, `withdrawal-policy.ts`, widget meta | §2.3–§2.4 |
| `src/themes/default/theme.css` | 34 CSS custom properties in `:root` and `.dark` | §4.2 |
| `src/lib/widgets/layout-templates.ts` | Zone sets per layout template | §4.4 |
| `src/lib/email.ts` | 17,788 bytes of hardcoded Korean HTML | §5.1, A09 |
| `src/app/api/search/route.ts` | 17,470 bytes of MySQL FULLTEXT search | §5.1 F03 |
| `.gitignore` | Generated-artifact exclusions (L61–72) | §3.1, §6.6 |
| `Dockerfile`, `docker-compose.yml` | `node:20-slim`, `mysql:8.0` | §6.1 |
| `LICENSE` | MIT, Copyright © 2026 Nexibase | §7.4 |
| `docs/releases/` | 12 retained release notes (v0.31.0–v0.35.2) | §00 verification |

## Recovered Atlas pages

The rendered text of each route was captured with headless Chromium on 2026-12-07 and is included in `data/rendered/`.

| Route | Captured file | Characters |
|---|---|---|
| / | `data/rendered/page-home.txt` | 19,154 |
| /plugins | `data/rendered/page-plugins.txt` | 10,438 |
| /data-model | `data/rendered/page-data-model.txt` | 6,347 |
| /design-system | `data/rendered/page-design-system.txt` | 6,780 |
| /refactor | `data/rendered/page-refactor.txt` | 24,073 |
| /ship | `data/rendered/page-ship.txt` | 15,441 |

## Provenance of each bundle file

| File | Recovered | Regenerated |
|---|---|---|
| `README.md` | — | Entirely regenerated (index and legend) |
| `00-provenance-and-method.md` | Collection inventory | Method, verification matrix, discrepancies |
| `01-architecture-deep-dive.md` | `facts`, `layers`, `codegen`, `flows` (70 records) | §1.6 request walkthrough, §1.7 notes |
| `02-plugin-system.md` | `plugin-anatomy`, `plugins` (23 records) | §2.3 real plugin shape, §2.4 walkthrough, §2.5–§2.6 |
| `03-data-model.md` | `models` (24 records) | §3.1 merge analysis, §3.3 migration strategy |
| `04-design-system.md` | `layers` ordinals 30–32 (3 records) | §4.1 seam map, §4.2 token contract, §4.3–§4.5 |
| `05-agnostic-refactor.md` | `findings`, `recs` (25 records) | §5.3 sequencing, §5.4 what is already neutral |
| `06-clone-modify-extend.md` | `runbook` (21 records) | §6.1 prerequisites, §6.3 dev loop, §6.4 impact map, §6.5 recipes, §6.6–§6.7 |
| `07-white-label-and-ship.md` | `whitelabel`, `risks` (33 records) | §7.3 ordering, §7.4 MIT checklist, §7.5 launch checklist |
| `08-more-agnostic-suggestions.md` | — | Entirely regenerated (16 suggestions) |
| `SOURCES.md` | — | Entirely regenerated |

## Licence of the upstream project

```text
MIT License

Copyright (c) 2026 Nexibase

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## What is *not* sourced

Two categories of content in this bundle carry no external citation, by design:

- **Effort and calendar estimates** in `05-agnostic-refactor.md` and `08-more-agnostic-suggestions.md` are this bundle's judgement, not measurements. They are labelled as estimates wherever they appear.
- **The Atlas's own analytical claims** (for example "the single most common failure is rebranding before understanding the plugin compiler") are reproduced as the Atlas's opinion and are tagged RECOVERED, not asserted as fact by this bundle.
