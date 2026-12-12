# NexiBase Architecture Research — Single-File Edition

All eleven Markdown files of the bundle concatenated in reading order, so the
content can be read or copied without unzipping anything. The ZIP edition
(`nexibase-research-markdown.zip`) additionally contains `data/research.json`,
the twelve CSV exports and the rendered page captures.

## Contents

- [README.md](#file-README-md)
- [00-provenance-and-method.md](#file-00-provenance-and-method-md)
- [01-architecture-deep-dive.md](#file-01-architecture-deep-dive-md)
- [02-plugin-system.md](#file-02-plugin-system-md)
- [03-data-model.md](#file-03-data-model-md)
- [04-design-system.md](#file-04-design-system-md)
- [05-agnostic-refactor.md](#file-05-agnostic-refactor-md)
- [06-clone-modify-extend.md](#file-06-clone-modify-extend-md)
- [07-white-label-and-ship.md](#file-07-white-label-and-ship-md)
- [08-more-agnostic-suggestions.md](#file-08-more-agnostic-suggestions-md)
- [SOURCES.md](#file-SOURCES-md)

---

<a id="file-README-md"></a>

<!-- ===== file: README.md ===== -->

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

---

<a id="file-00-provenance-and-method-md"></a>

<!-- ===== file: 00-provenance-and-method.md ===== -->

# 00 · Provenance and Method

This file explains, in full, where every sentence in the bundle comes from. It exists because the bundle mixes two kinds of material: a recovered research database that belongs to the Atlas site, and new research written for this bundle. The distinction matters — a reader planning a fork needs to know which claims are the site's and which are this bundle's.

## 1. The attachment and what it pointed at

The task arrived with a single-line attachment:

```text
agent deployment: https://nexibase-architecture-atl-mtac.arcada.app
```

That URL is the live deployment of the **NexiBase Architecture Atlas**, a six-page research site about the `nexibase/nexibase` repository. It is a single-page application (Vite build, hashed asset names, client-side routing) served from Vercel behind Cloudflare. The HTML shell is 30,465 bytes and contains no research text of its own — every paragraph is fetched at runtime.

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: capture of `https://nexibase-architecture-atl-mtac.arcada.app/` on 2026-12-07; response headers `x-vercel-cache: MISS`, `server: cloudflare`.*

## 2. Recovering the site's database

The bundle's JavaScript (`/assets/index-CR0MqvEq.js`, 512,181 bytes) contains exactly one content request: `fetch("/research.json")`. That file is the site's entire database — not a summary of it. It was downloaded unmodified (148,938 bytes) and is reproduced byte-for-byte in this bundle at `data/research.json`.

Two further recovery passes were run for completeness:

1. **Rendered text.** Each of the six routes was loaded in a headless Chromium and its visible text captured (`data/rendered/*.txt`). This preserves the page-level framing — kickers, ledes, stat blocks — that is not stored in the JSON.
2. **Bundle inspection.** The compiled page components were read to recover the six section ledes and the navigation labels, which are hardcoded in the application rather than in the database.

## 3. What the database contains

`/research.json` is a JSON object with 12 keys, each an array of records sharing one schema: `id`, `collection`, `ordinal`, `title`, `subtitle`, `body`, `tags`, `meta`, `severity`, `effort`, `impact`, `source_url`, `created_at`. The `meta` object carries collection-specific detail — field lists for models, commands for the runbook, scores for recommendations.

| Collection | Records | Covers | Scope |
|---|---|---|---|
| `facts` | 17 | Stack and release facts | Versions, licence, plugin inventory, hosting model, cadence |
| `layers` | 26 | Architecture layers and domain engines | The six-layer stack plus 19 subsystem engines and 3 built-in themes |
| `codegen` | 17 | Build-time code generation | The 17 files the three scanners write |
| `plugin-anatomy` | 14 | Plugin contract anatomy | The 14 files a plugin folder may contain |
| `plugins` | 9 | Bundled plugin inventory | 4 core feature sets, 4 bundled plugins, 1 submodule |
| `flows` | 10 | Request and build flows | 10 end-to-end traces from edge to database |
| `models` | 24 | Data model | All 24 Prisma models with fields, relations and indexes |
| `findings` | 12 | Findings F01–F12 | The couplings that make NexiBase a Korean Next.js app |
| `recs` | 13 | Recommendations R01–R13 | Vendor-neutral seams, scored for effort, impact and payoff |
| `whitelabel` | 21 | White-label task list | 21 rebranding tasks with file, effort and coupling |
| `runbook` | 21 | Ship runbook | 21 steps across 8 phases, with commands |
| `risks` | 12 | Risk register | 12 operational, security and compliance risks |

All 196 records carry `created_at` timestamps of 2026-11-09, which is when the Atlas database was authored. Every record's `source_url` field is `null`: the Atlas does not cite per-record sources, which is precisely why this bundle adds its own citation layer.

## 4. Regenerating against the repository

Because the Atlas database is a snapshot with no per-record citations, every architectural claim that matters for a fork was re-derived from the repository itself:

- **Reference commit:** `nexibase/nexibase@f13049069534d5ed5130098e99973b6042a50f26` — "chore: upgrade Next.js to 16.4.3 (#55)" — committed 2026-10-26T10:18:44+09:00.
- **Package version:** `0.35.2` (matches the Atlas header `V0.35.2`).
- **Method:** a shallow clone, then programmatic extraction of version strings, directory listings, file sizes and line numbers (`build/verify_repo.py`). No claim in this bundle rests on memory.

The extraction script is deterministic and re-runnable: `python3 build/verify_repo.py` reproduces `build/repo-facts.json`, which every REGENERATED block cites.

## 5. Verification matrix

Each row is a claim recovered from the Atlas, the evidence found in the repository, and the verdict. Rows marked *Confirmed* back a **RECOVERED + VERIFIED** tag in the body of the bundle.

| Atlas claim | Evidence at `f130490` | Verdict |
|---|---|---|
| Next.js 16.4.3 is the framework (`facts` #1) | `package.json` → `"next": "16.4.3"` (pinned, not a range) | Confirmed |
| React 19.2.5 (`facts` #2) | `package.json` → `"react": "^19.2.5"`, `"react-dom": "^19.2.5"` | Confirmed |
| Prisma 6.12 → MySQL (`facts` #5) | `package.json` → `"@prisma/client": "^6.12.0"`, `"prisma": "^6.12.0"`, `"mysql2": "^3.14.2"` | Confirmed |
| NextAuth v4 with JWT strategy (`facts` #6) | `package.json` → `"next-auth": "^4.24.13"`; `src/lib/auth-options.ts:217` sets `strategy: "jwt"` | Confirmed |
| next-intl 4.9 with locale-prefixed routing (`facts` #7) | `package.json` → `"next-intl": "^4.9.1"`; `src/app/[locale]/` route group | Confirmed |
| Tailwind v4 (`facts` #4) | `package.json` devDependencies → `"tailwindcss": "^4"`, `"@tailwindcss/postcss": "^4"` | Confirmed |
| Tiptap 3.13 (`facts` #8) | `package.json` → `"@tiptap/react": "^3.13.0"` and five sibling packages at `^3.13.0` | Confirmed |
| 24 core models (`facts`, site stat block) | `grep -c '^model ' prisma/schema.base.prisma` → 24 | Confirmed |
| 4 core + 4 bundled + 1 submodule (`facts` #12) | `src/plugins/` contains 5 folders: `countdown-timer`, `polls`, `vibe-coding-recipes`, `weather-widget` + `shop`; `.gitmodules` declares `src/plugins/shop` as a submodule | Confirmed |
| Plugin metadata is regex-parsed (`findings` #1 / F01) | `scripts/scan-plugins.js:39` and `:43` build `new RegExp(...)` per field | Confirmed |
| Plugin source is executed during the build (`findings` #2 / F02) | `scripts/scan-plugins.js:138` and `:687` call `new Function('return ' + arrayStr)` | Confirmed |
| Plugin relations are injected before `@@index([email])` (`models` #1) | `scripts/scan-plugins.js:589` matches the `\n  @@index([email])` anchor | Confirmed |
| Middleware imports Prisma and calls back over HTTP (`findings` #6 / F06) | `src/proxy.ts:5` imports `@/lib/prisma`; `src/proxy.ts:112` performs the internal `fetch` | Confirmed |
| Three hardcoded OAuth providers with dangerous email linking (`findings` #4 / F04) | `src/lib/auth-options.ts:[72, 79, 86]` — `allowDangerousEmailAccountLinking: true` on Google, Naver and Kakao | Confirmed |
| Default locale falls back to `ko` (`whitelabel` #22) | `src/lib/site-settings.ts:[31, 49]` | Confirmed |
| Email templates are ~18 KB of hardcoded Korean HTML (`whitelabel` #9) | `src/lib/email.ts` measures 17,788 bytes at `f130490` | Confirmed (17.8 KB) |
| Search is a ~17 KB MySQL FULLTEXT route (`whitelabel` #27) | `src/app/api/search/route.ts` measures 17,470 bytes; `prisma/schema.base.prisma:331` declares `@@fulltext([title, content])` | Confirmed |
| `deploy/home/` is operator-only tooling (`facts` #16) | Directory exists at the repository root with `deploy.py`, `audit.py`, `config.json` and its own README | Confirmed |
| ~35 releases in 6 months (`facts` #15) | `docs/releases/` retains 12 versioned notes (`v0.31.0.md` … `v0.35.2.md`); older notes are pruned | Partly verifiable — the retained notes cover v0.31–v0.35 only |
| Live GitHub snapshot: 18 stars, 6 forks (`facts` #999) | Atlas record carries `fetchedAt: 2026-12-07T18:27:13Z`; the GitHub REST API returned the same values to this bundle's own query on the same day | Confirmed at capture time |

### Discrepancies and qualifications found during verification

1. **The plugin contract example is generic, not literal.** The Atlas shows a `plugin.ts` skeleton that includes a `myPageMenus` array. The real `src/plugins/polls/plugin.ts` at `f130490` declares only `name`, `description`, `version`, `author`, `authorDomain`, `repository`, `slug` and `defaultEnabled`. `myPageMenus` is an optional capability the scanner also reads, not a required field. The contract is quoted as recovered; the walkthrough in `02-plugin-system.md` uses the minimal real shape.
2. **Release count is only partly checkable.** The Atlas states "~35 releases in 6 months". `docs/releases/` retains 12 files (a README plus 11 versioned notes from v0.31.0 to v0.35.2), so the full history is not in the tree. The claim is plausible given the version number but is marked **UNVERIFIED** beyond v0.31.
3. **The repository is older than the Atlas snapshot.** `f130490` is dated 2026-10-26; the Atlas database was authored 2026-11-09. No claim in the Atlas was found to describe post-`f130490` work, but a reader should treat the Atlas as the later of the two artefacts.
4. **Star and fork counts are live, not fixed.** The Atlas fetches them from the GitHub REST API per request and stores a snapshot with `fetchedAt`. The values in this bundle (18 stars, 6 forks, 11,070 KB, 1 open issue) are stamped 2026-12-07 and will drift.

## 6. What was deliberately *not* regenerated

The Atlas research is high quality and internally consistent; there was no reason to rewrite it. This bundle therefore:

- reproduces all 196 records verbatim, with their collection and record id attached;
- adds framing, ordering and cross-references between records that the site presents as independent cards;
- adds new material only where the Atlas stops: a from-scratch plugin walkthrough, a fork migration strategy, a change-impact map, a dependency-aware sequencing plan for R01–R13, and fifteen further agnostic seams (`08-more-agnostic-suggestions.md`).

## 7. Reproducing this bundle

```bash
python3 build/recover_site.py    # Atlas crawl + /research.json download + rendered text
python3 build/verify_repo.py     # repository evidence -> build/repo-facts.json
python3 build/make_bundle.py     # Markdown + CSV + manifest -> dist/*.zip
```

Checksums for every emitted file are written to `data/manifest.json`, so a reader can confirm that `data/research.json` in this bundle is byte-identical to the file the site served.

---

<a id="file-01-architecture-deep-dive-md"></a>

<!-- ===== file: 01-architecture-deep-dive.md ===== -->

# 01 · Architecture Deep Dive

A CMS that treats plugins as the unit of product, not the unit of code.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **RECOVERED** — the section lede below is the Atlas page lede, recovered from the compiled page component `src/pages/Architecture.tsx` in the site bundle.*

NexiBase is a Next.js 16 App Router application whose entire feature surface is assembled at build time by scanning a folder of conventions. The kernel owns authentication, persistence, layout, theming and the widget grid; everything else — boards, shop, polls, FAQs, policies — is a folder under `src/plugins/` that declares what it is and what it brings with it. Understanding that one decision explains almost every other design choice in the repository.

## 1.1 The stack, fact by fact

These are the Atlas's own stack facts. Each is followed by the verification status against `nexibase/nexibase@f130490`.

| # | Fact | Role | Verified at `f130490` |
|---|---|---|---|
| 1 | **Next.js 16.4.3** | framework | `"next": "16.4.3"` |
| 2 | **React 19.2.5** | runtime | `"react": "^19.2.5"` |
| 3 | **TypeScript 5.x** | language | `"typescript": "^5"` |
| 4 | **Tailwind CSS 4 + shadcn/ui** | styling | `"tailwindcss": "^4"` + `@tailwindcss/postcss` |
| 5 | **Prisma 6.12 → MySQL 8+** | persistence | `"@prisma/client": "^6.12.0"` |
| 6 | **NextAuth.js v4 (JWT)** | authentication | `"next-auth": "^4.24.13"` |
| 7 | **next-intl 4.9** | internationalisation | `"next-intl": "^4.9.1"` |
| 8 | **Tiptap 3.13** | editor | `"@tiptap/react": "^3.13.0"` |
| 9 | **Sharp 0.34** | media pipeline | `"sharp": "^0.34.5"` |
| 10 | **Node 20.9+ · Docker · PM2** | hosting model | `Dockerfile`, `docker-compose.yml`, `ecosystem.config.js` |
| 11 | **MIT licence** | licence | `LICENSE` → MIT, Copyright © 2026 Nexibase |
| 12 | **4 core + 4 bundled + 1 submodule** | plugin inventory | 5 folders in `src/plugins/` + `.gitmodules` |
| 13 | **en + ko language packs** | i18n | `src/locales/en.json`, `src/locales/ko.json` |
| 14 | **node:test + tsx** | testing | `"test": "tsx --test ..."` + `node --test` |
| 15 | **~35 releases in 6 months** | cadence | `docs/releases/` retains v0.31.0–v0.35.2 |

### 1. Next.js 16.4.3

*framework*

App Router, Turbopack dev + build. Next 16 renamed the middleware file to src/proxy.ts — the middleware entrypoint in this repo. Uses async params (params is a Promise in every route component).

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #1 (ordinal 1), created 2026-11-09.*

---

### 2. React 19.2.5

*runtime*

React 19 with Server Components as the default rendering model. Most pages are async server components that read Prisma directly.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #2 (ordinal 2), created 2026-11-09.*

---

### 3. TypeScript 5.x

*language*

Strict-mode TypeScript. The plugin compiler emits generated .ts files that are type-checked as part of the build, so a malformed plugin surfaces as a type error, not a runtime error.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #3 (ordinal 3), created 2026-11-09.*

---

### 4. Tailwind CSS 4 + shadcn/ui

*styling*

Tailwind v4 with the new @theme token system. UI primitives are Radix-based shadcn components vendored into src/components/ui rather than pulled from a registry.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #4 (ordinal 4), created 2026-11-09.*

---

### 5. Prisma 6.12 → MySQL 8+

*persistence*

Prisma ORM against MySQL. The schema is a build artifact: schema.base.prisma is the source of truth for core models, plugin schemas are merged into it by scan-plugins.js.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #5 (ordinal 5), created 2026-11-09.*

---

### 6. NextAuth.js v4 (JWT)

*authentication*

next-auth 4.24 with a JWT session strategy (not database sessions) and @auth/prisma-adapter for OAuth account linking. Credentials provider does its own bcryptjs comparison against the User table.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #6 (ordinal 6), created 2026-11-09.*

---

### 7. next-intl 4.9

*internationalisation*

Locale-prefixed routing (/en, /ko) with middleware negotiation. The proxy force-overrides the NEXT_LOCALE cookie from the database site_locale setting so the browser cannot drift from the server.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #7 (ordinal 7), created 2026-11-09.*

---

### 8. Tiptap 3.13

*editor*

Rich text editor for board posts and widget content, with image drag-and-drop uploading through /api/tiptap-image-upload. A smaller MiniEditor is used for comments and admin fields.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #8 (ordinal 8), created 2026-11-09.*

---

### 9. Sharp 0.34

*media pipeline*

Server-side image processing: resize, WebP conversion and thumbnail generation for attachments, avatars, banners and Tiptap images. Writes to the local filesystem under public/uploads.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #9 (ordinal 9), created 2026-11-09.*

---

### 10. Node 20.9+ · Docker · PM2

*hosting model*

Requires a long-lived Node server — there is no serverless-first path. Dockerfile and docker-compose.yml ship in-repo; ecosystem.config.js defines a PM2 process for bare-metal installs.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #10 (ordinal 10), created 2026-11-09.*

---

### 11. MIT licence

*licence*

You may use, modify, sublicense, sell and white-label. Obligations: keep the copyright notice and the licence text. No copyleft, no source-disclosure, no trademark grant — do not call your product 'NexiBase'.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #11 (ordinal 11), created 2026-11-09.*

---

### 12. 4 core + 4 bundled + 1 submodule

*plugin inventory*

Core always-on features: boards, contents, policies, faqs (these keep stable URLs and live in src/features). Bundled plugins in src/plugins: polls, vibe-coding-recipes, countdown-timer, weather-widget. shop is a git submodule.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #12 (ordinal 12), created 2026-11-09.*

---

### 13. en + ko language packs

*i18n*

Two locales ship today. Adding a language requires two files: src/locales/{locale}.json and src/lib/install/seed-{locale}.ts. The scanner registers it automatically and the /install wizard shows a new button.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #13 (ordinal 13), created 2026-11-09.*

---

### 14. node:test + tsx

*testing*

Unit tests colocated next to source (*.test.ts) run through tsx --test. Plus scripts/core-features.test.cjs and a check-no-cookie-consent guard that fails the build. No Playwright/Cypress end-to-end suite in CI.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #14 (ordinal 14), created 2026-11-09.*

---

### 15. ~35 releases in 6 months

*cadence*

v0.1 through v0.35.2 between April and October 2026, driven by a single primary maintainer. Fast iteration, low bus factor, and upstream will not coordinate with your fork's release schedule.

Tags: `#stack`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #15 (ordinal 15), created 2026-11-09.*

### Live repository snapshot

The final `facts` record is not a static fact: the Atlas fetches it from the GitHub REST API per request. It is reproduced as served.

### 1. github_live

*Live GitHub API snapshot*

Pulled server-side from the GitHub REST API on request.

Tags: `#live`

> *Provenance: **RECOVERED** — Atlas research DB, collection `facts`, record #196 (ordinal 999), created 2026-11-09.*

## 1.2 The layered stack

> *Provenance: **RECOVERED** — collection `layers`, records with `meta.order` 1–7. The Atlas page calls this "the six-layer stack"; seven records carry an `order` because the build-time compiler is counted separately from the six runtime layers. This bundle keeps all seven and labels the distinction.*

Read top-down: a request enters at the edge and flows toward the database, while data flows back up. The ordering is not decorative — every layer below assumes the one above has already run.

### 1. Edge / Proxy

*Install gate · locale forcing · plugin blocking · session cookie re-anchor*

The single entry gate. It resolves install state, forces the locale, runs next-intl negotiation, blocks routes belonging to disabled plugins, and re-anchors the session cookie. Everything else in the system can be reasoned about only after this file has run.

**Responsibilities**


- Determine install state from the site_initialized setting and the user count, cached in-process
- Redirect to /install or /setup-required when the database is unreachable or empty
- Force the NEXT_LOCALE cookie from the database site_locale so browser and server never disagree
- Block requests whose path matches a disabled plugin slug, rewriting to /not-found
- Re-issue the next-auth session cookie with explicit httpOnly / sameSite / secure flags

**Technology** — `NextRequest / NextResponse` · `next-intl middleware` · `Prisma` · `Prisma`

**Key files** — `src/proxy.ts`, `src/i18n/routing.ts`, `src/i18n/request.ts`

**Fork note** — src/proxy.ts imports Prisma directly, which forces the Node runtime for middleware and blocks an Edge deployment. It also performs an internal HTTP fetch per plugin slug per request — the single biggest performance liability in the request path.

**Coupling risk:** high

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #17 (ordinal 1), created 2026-11-09.*

---

### 2. Routing & Locale Shell

*Locale-prefixed App Router + catch-all widget pages + generated plugin wrappers*

Locale-prefixed App Router. Static segments are declared explicitly; a catch-all [...slug] resolves anything else against the widget-page table. Plugin routes are thin re-export wrappers generated at build time into this tree, which is why a plugin's page files never live under src/app.

**Responsibilities**


- Locale segment as the first path element, negotiated by next-intl
- Catch-all resolution against WidgetPage rows for arbitrary public URLs
- Generated per-plugin route wrappers that re-export the plugin's own page components
- Route handlers under src/app/api mirroring the plugin api/ folders
- Per-page SEO metadata, robots directives and canonical URLs driven by WidgetPage columns

**Technology** — `Next.js 16 App Router` · `React Server Components` · `next-intl` · `Prisma`

**Key files** — `src/app/[locale]/layout.tsx`, `src/app/[locale]/[...slug]/page.tsx`, `src/app/[locale]/page.tsx`, `src/app/sitemap.ts`, `src/app/api/**/route.ts`

**Fork note** — The catch-all [...slug] page is also the widget-page renderer: any slug without a matching route is looked up in the WidgetPage table and rendered through the widget grid. Content pages, FAQs and policies all resolve through this single mechanism.

**Coupling risk:** medium

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #18 (ordinal 2), created 2026-11-09.*

---

### 3. Plugin Runtime

*Convention-driven modules compiled at build time into a static manifest*

Plugins are not loaded, registered or sandboxed at runtime. They are compiled. A build script reads the folder, emits a manifest, merges schemas, writes route wrappers and builds the widget registry. The runtime only ever consults the generated manifest plus two Setting rows per plugin.

**Responsibilities**


- Discover plugin folders and parse plugin.ts metadata
- Emit the plugin manifest consumed by admin UI, routing and the proxy
- Merge plugin Prisma models and User relations into one schema
- Generate Next.js page and route wrappers for every plugin route, api and admin surface
- Enforce per-plugin withdrawal policies at build time
- Resolve enable/disable state and slug overrides from the Setting table

**Technology** — `Node fs` · `regex source parsing` · `new Function()` · `Prisma`

**Key files** — `src/plugins/**`, `src/lib/plugins.ts`, `src/plugins/_generated.ts`, `src/app/api/admin/plugins/**`

**Fork note** — Because the runtime contract is a generated manifest, there is no stable public API for plugin authors. A plugin compiled against v0.35.2 will not compile against v0.30. Publish a plugin-kit package to fix this before you let third parties write plugins.

**Coupling risk:** high

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #19 (ordinal 3), created 2026-11-09.*

---

### 4. Application Kernel

*Boards, comments, content, FAQs, policies, notifications, messaging, email, search, install wizard*

Everything that is not a plugin: boards, comments, reactions, content pages, FAQs, policies, notifications, direct messages, email, search, installation wizard and the admin dashboard. This is where the real product complexity lives, and it is the part with no extension points.

**Responsibilities**


- Board CRUD with per-board read/write/comment membership flags
- Threaded comments, reactions and secret posts
- In-app and email notifications with per-user channel preferences
- Direct messages with UUID-addressed threads, cursor pagination and per-viewer hiding
- Versioned policies, FAQs with feedback and view ledgers
- Full-text search over posts
- Installation wizard that seeds boards, menus and the administrator

**Technology** — `React Server Components` · `Prisma` · `nodemailer` · `isomorphic-dompurify` · `jsonwebtoken`

**Key files** — `src/features/**`, `src/lib/notification.ts`, `src/lib/email.ts`, `src/lib/messaging.ts`, `src/lib/install/**`, `src/app/api/**`

**Fork note** — src/lib/email.ts is roughly 18KB of hardcoded Korean HTML templates and src/lib/notification.ts carries Korean subject and body defaults. Both are the largest single localisation debt in the codebase.

**Coupling risk:** high

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #20 (ordinal 4), created 2026-11-09.*

---

### 5. Presentation System

*Layout swapping · CSS-variable theming · data-driven widget grid*

Three independent presentation surfaces. Layouts swap Header/HomePage/Footer as a unit. Themes are CSS custom-property sheets loaded server-side. Widgets are a registry of components placed into a 12-column, five-zone grid that admins compose through drag-and-drop.

**Responsibilities**


- Swap Header, HomePage and Footer as a unit via a layout folder
- Apply a CSS-variable theme server-side with no flash of unstyled content
- Allow runtime style overrides through custom.css with no rebuild
- Register widgets from metadata files into a dynamic import registry
- Render widget pages from the 12-column five-zone grid layout
- Expose per-widget settings schemas as admin forms

**Technology** — `Tailwind CSS 4` · `next/dynamic` · `dnd-kit` · `Radix UI` · `recharts`

**Key files** — `src/layouts/**`, `src/themes/**`, `src/widgets/**`, `src/lib/widgets/**`, `src/app/globals.css`, `src/app/custom.example.css`

**Fork note** — This is the strongest layer for white-labeling. The theme and layout seams require no application code change; the widget seam requires no code change at all. custom.css even allows runtime visual tuning with no build step.

**Coupling risk:** low

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #21 (ordinal 5), created 2026-11-09.*

---

### 6. Persistence

*Prisma client over MySQL, one flat schema, one flat migration history*

A single MySQL database reached through a Prisma singleton. The schema is a build artifact assembled by textual concatenation, so the plugin boundary is invisible to the type system — plugin code queries core models as if they were its own.

**Responsibilities**


- Hold 24 core models plus every plugin model in one namespace
- Serve queries through a single Prisma client instance
- Own one flat, ordered migration history for the whole platform
- Provide MySQL FULLTEXT search over post title and content
- Store plugin state, slug overrides and site settings in a key/value Setting table

**Technology** — `Prisma 6.12` · `MySQL 8+` · `utf8mb4 / unicode_ci`

**Key files** — `prisma/schema.base.prisma`, `prisma/schema.prisma (generated)`, `prisma/migrations/**`, `src/lib/prisma.ts`

**Fork note** — Migration ownership is a real friction point: plugin authors cannot ship migrations independently, so every plugin schema change requires a coordinated prisma migrate deploy on the host. A per-plugin migration strategy or a schema-registry service would fix it.

**Coupling risk:** high

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #22 (ordinal 6), created 2026-11-09.*

---

### 7. Build-Time Compiler

*Filesystem scanning, source-text parsing, artifact emission*

Three Node scripts run before dev, before build and after install. They read the filesystem, parse source text, and write TypeScript and CSS into the source tree. The runtime's entire knowledge of the plugin, layout and theme worlds is the output of these scripts.

**Responsibilities**


- Discover plugin folders and parse their metadata from source text
- Emit the manifest, merged schema, route wrappers and widget registries
- Copy theme stylesheets into public/themes and emit the theme manifest
- Emit the layout manifest and the client-side component map
- Fail the build on slug collisions and missing withdrawal policies
- Merge core and plugin translation JSON into a single bundle per locale

**Technology** — `Node fs` · `RegExp` · `new Function()` · `JSON merge`

**Key files** — `scripts/scan-plugins.js`, `scripts/scan-layouts.js`, `scripts/scan-themes.js`, `scripts/check-no-cookie-consent.cjs`, `scripts/validate-withdrawal-policy.js`

**Fork note** — Two of these scripts write into src/ (src/messages/*.json, src/plugins/_generated.ts), which dirties the working tree on every build and creates CI drift. Emitting into a gitignored build directory would be strictly better.

**Coupling risk:** medium

Tags: `#layer`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #23 (ordinal 7), created 2026-11-09.*

## 1.3 The domain engines

> *Provenance: **RECOVERED** — collection `layers`, records with ordinals 10–25. These are the subsystems the Atlas presents as the "subsystem map": each one owns a slice of product behaviour and each is a candidate for extraction into the plugin model.*

The Atlas groups them by kind: domain engines (boards, content, FAQs, policies), engagement engines (notifications, messaging, menus, widget pages), compliance engines (withdrawal), identity (authentication and roles), and infrastructure engines (analytics, install wizard, attachments, search, i18n, theming).

| Engine | Kind | One-line role |
|---|---|---|
| **Board & Comment Engine** | domain engine | Board, comment, reaction, content, FAQ, policy, notification, messaging and settings engines that exist as core code rather than plugins. |
| **Community Primitives** | domain engine | Threaded comments with parentId, secret posts, reaction rows, view/like/comment counters and board-level membership flags for read, write, comment and list access.. |
| **Notifications** | engagement engine | In-app Notification rows plus optional email delivery, gated by per-user NotificationPreference flags for comment, reply, mention, order and DM events.. |
| **Direct Messages** | messaging engine | One-to-one threads addressed by UUID so sequential ids cannot be enumerated, cursor pagination loading the newest 30 messages, five-second polling only while a thread is open, and per-viewer hiding that auto-restores when the other party writes.. |
| **Policies** | legal content engine | Versioned policies keyed by slug and version with an isActive flag, so a policy change publishes a new version rather than mutating a document that users may have already agreed to.. |
| **FAQs** | support content engine | Categories, ordering, published flag, a helpful/notHelpful ledger and an immutable per-viewer view ledger keyed by user or signed visitor.. |
| **Menus** | navigation engine | A tree of Menu rows with position (header/footer), parent/child relations, icons, sort order, visibility and a drag-and-drop reorder endpoint that writes the new ordering.. |
| **Widget Pages** | composition engine | WidgetPage rows describe a page (slug, layout template, SEO fields) and PageWidget rows place registered widgets into zones with column and row spans and JSON settings.. |
| **Withdrawal & Privacy** | compliance engine | Two-phase account withdrawal: a synchronous transaction that anonymises the User row, unlinks OAuth accounts and writes an audit job, then an asynchronous pass that walks the per-plugin policy manifest and batch-deletes rows. |
| **Authentication & Roles** | identity engine | Email and social sign-in with a Prisma adapter, JWT sessions, a role field, per-account status (active, inactive, banned, withdrawn) and a policy gate that can disable email login or new registration entirely.. |
| **Analytics** | observability engine | GoogleAnalytics.tsx plus a server-side GA4 Data API client and an admin connection test, both driven by admin-supplied credentials. |
| **Install Wizard** | provisioning engine | The /install route picks a language, creates the first administrator, writes the site name and seeds default boards, menus and widgets from the locale-specific seed file.. |
| **Attachments & Uploads** | media engine | Attachment rows track filename, stored name, path, size, MIME type, download count and thumbnail path. |
| **Search** | discovery engine | MySQL FULLTEXT over Post.title and Post.content, with a 17KB search route handling filtering across boards, categories, dates and authors.. |
| **Internationalisation** | i18n engine | Locale-prefixed routing where the proxy forces the database site_locale over the browser preference, and message bundles are the shallow merge of core and every enabled plugin's locale JSON.. |
| **Theme Runtime** | theming engine | Three shipped themes — default, cool-blue and ocean-blue — each a theme.css of CSS custom properties plus an optional theme.meta.ts. |

### 10. Board & Comment Engine

*domain engine*

Board, comment, reaction, content, FAQ, policy, notification, messaging and settings engines that exist as core code rather than plugins. Each one is a candidate for extraction into the plugin model if you want third parties to extend them.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #24 (ordinal 10), created 2026-11-09.*

---

### 11. Community Primitives

*domain engine*

Threaded comments with parentId, secret posts, reaction rows, view/like/comment counters and board-level membership flags for read, write, comment and list access.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #25 (ordinal 11), created 2026-11-09.*

---

### 12. Notifications

*engagement engine*

In-app Notification rows plus optional email delivery, gated by per-user NotificationPreference flags for comment, reply, mention, order and DM events.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #26 (ordinal 12), created 2026-11-09.*

---

### 13. Direct Messages

*messaging engine*

One-to-one threads addressed by UUID so sequential ids cannot be enumerated, cursor pagination loading the newest 30 messages, five-second polling only while a thread is open, and per-viewer hiding that auto-restores when the other party writes.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #27 (ordinal 13), created 2026-11-09.*

---

### 14. Policies

*legal content engine*

Versioned policies keyed by slug and version with an isActive flag, so a policy change publishes a new version rather than mutating a document that users may have already agreed to.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #28 (ordinal 14), created 2026-11-09.*

---

### 15. FAQs

*support content engine*

Categories, ordering, published flag, a helpful/notHelpful ledger and an immutable per-viewer view ledger keyed by user or signed visitor.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #29 (ordinal 15), created 2026-11-09.*

---

### 16. Menus

*navigation engine*

A tree of Menu rows with position (header/footer), parent/child relations, icons, sort order, visibility and a drag-and-drop reorder endpoint that writes the new ordering.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #30 (ordinal 16), created 2026-11-09.*

---

### 17. Widget Pages

*composition engine*

WidgetPage rows describe a page (slug, layout template, SEO fields) and PageWidget rows place registered widgets into zones with column and row spans and JSON settings.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #31 (ordinal 17), created 2026-11-09.*

---

### 18. Withdrawal & Privacy

*compliance engine*

Two-phase account withdrawal: a synchronous transaction that anonymises the User row, unlinks OAuth accounts and writes an audit job, then an asynchronous pass that walks the per-plugin policy manifest and batch-deletes rows. Every plugin must declare a policy or the build fails.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #32 (ordinal 18), created 2026-11-09.*

---

### 19. Authentication & Roles

*identity engine*

Email and social sign-in with a Prisma adapter, JWT sessions, a role field, per-account status (active, inactive, banned, withdrawn) and a policy gate that can disable email login or new registration entirely.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #33 (ordinal 19), created 2026-11-09.*

---

### 20. Analytics

*observability engine*

GoogleAnalytics.tsx plus a server-side GA4 Data API client and an admin connection test, both driven by admin-supplied credentials. Analytics identity is hardcoded to Google.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #34 (ordinal 20), created 2026-11-09.*

---

### 21. Install Wizard

*provisioning engine*

The /install route picks a language, creates the first administrator, writes the site name and seeds default boards, menus and widgets from the locale-specific seed file.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #35 (ordinal 21), created 2026-11-09.*

---

### 22. Attachments & Uploads

*media engine*

Attachment rows track filename, stored name, path, size, MIME type, download count and thumbnail path. Images are processed by Sharp into WebP and written under public/uploads; there is no object-storage abstraction.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #36 (ordinal 22), created 2026-11-09.*

---

### 23. Search

*discovery engine*

MySQL FULLTEXT over Post.title and Post.content, with a 17KB search route handling filtering across boards, categories, dates and authors.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #37 (ordinal 23), created 2026-11-09.*

---

### 24. Internationalisation

*i18n engine*

Locale-prefixed routing where the proxy forces the database site_locale over the browser preference, and message bundles are the shallow merge of core and every enabled plugin's locale JSON.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #38 (ordinal 24), created 2026-11-09.*

---

### 25. Theme Runtime

*theming engine*

Three shipped themes — default, cool-blue and ocean-blue — each a theme.css of CSS custom properties plus an optional theme.meta.ts. The scanner copies the stylesheet to public/themes and emits a manifest.

Tags: `#subsystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #39 (ordinal 25), created 2026-11-09.*

## 1.4 The build-time compiler and its 17 artifacts

> *Provenance: **RECOVERED** — collection `codegen`. Three scanners (`scan-plugins.js`, `scan-layouts.js`, `scan-themes.js`) run before every `dev`, `build` and `postinstall`, and each writes generated files into the source tree.*

This is the part of NexiBase that most surprises new maintainers: there is no runtime plugin loader. The runtime reads *generated TypeScript*, and the generator runs on every build.

| # | Artifact | Scanner | Consumers |
|---|---|---|---|
| 1 | `src/plugins/_generated.ts` | `scan-plugins.js` | src/lib/plugins.ts, admin plugin list, proxy plugin blocking |
| 2 | `prisma/schema.prisma` | `scan-plugins.js` | prisma generate, prisma migrate, all server code |
| 3 | `src/app/[locale]/<slug>/**/page.tsx` | `scan-plugins.js` | Next.js App Router |
| 4 | `src/app/api/<slug>/**/route.ts` | `scan-plugins.js` | Next.js route handlers, fetch calls from plugin UI |
| 5 | `src/app/[locale]/admin/<slug>/page.tsx` | `scan-plugins.js` | admin sidebar and pages |
| 6 | `src/app/api/admin/<slug>/**/route.ts` | `scan-plugins.js` | admin client mutations |
| 7 | `src/lib/widgets/_generated-registry.ts` | `scan-plugins.js` | WidgetRenderer, admin widget palette, drag-and-drop editor |
| 8 | `src/lib/widgets/_generated-metadata.ts` | `scan-plugins.js` | server components, admin page previews, sitemap generation |
| 9 | `src/lib/widgets/_generated-header-widgets.ts` | `scan-plugins.js` | src/layouts/default/Header.tsx |
| 10 | `src/lib/withdrawal/_generated-policies.ts` | `scan-plugins.js` | executeWithdrawalPhase2, admin withdrawal audit page |
| 11 | `src/i18n/_generated-locales.ts` | `scan-plugins.js` | next-intl routing, install wizard language picker |
| 12 | `src/lib/install/_generated-registry.ts` | `scan-plugins.js` | src/lib/install/runInstall.ts, /install/setup page |
| 13 | `src/messages/{locale}.json` | `scan-plugins.js` | next-intl message loading at runtime |
| 14 | `src/layouts/_generated.ts` | `scan-layouts.js` | layout-loader.ts, SiteShell |
| 15 | `src/layouts/_component-map.ts` | `scan-layouts.js` | SiteShell, layout-loader.ts |
| 16 | `src/themes/_generated.ts` | `scan-themes.js` | theme-provider.tsx, admin theme picker, theme-loader.tsx |
| 17 | `public/themes/<theme>.css` | `scan-themes.js` | root layout stylesheet link |

### 1. src/plugins/_generated.ts

*scan-plugins.js*

The runtime's view of the plugin world: name, slug, version, author, defaultEnabled, and boolean capability flags for routes, api, admin, widgets, menus and schema, plus the parsed header/footer menus, widget metas, admin menus and myPage menus.

**Scanner:** `scan-plugins.js` · **Kind:** manifest

**Consumers:** src/lib/plugins.ts, admin plugin list, proxy plugin blocking

**Produces:** `pluginManifest: Record<string, PluginMeta>`

Tags: `#manifest`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #43 (ordinal 1), created 2026-11-09.*

---

### 2. prisma/schema.prisma

*scan-plugins.js*

The single flat Prisma schema Prisma actually generates a client from: core models from schema.base.prisma, then every plugin's models appended verbatim, with plugin User relations spliced in.

**Scanner:** `scan-plugins.js` · **Kind:** schema

**Consumers:** prisma generate, prisma migrate, all server code

**Produces:** `merged schema = base + plugin models + injected User relations`

Tags: `#schema`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #44 (ordinal 2), created 2026-11-09.*

---

### 3. src/app/[locale]/<slug>/**/page.tsx

*scan-plugins.js*

For each page.tsx inside a plugin's routes/ folder, a one-line re-export wrapper is written into the App Router tree, including generateMetadata when the source exports it.

**Scanner:** `scan-plugins.js` · **Kind:** routing

**Consumers:** Next.js App Router

**Produces:** `export { default, generateMetadata } from '@/plugins/<folder>/routes/...'`

Tags: `#routing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #45 (ordinal 3), created 2026-11-09.*

---

### 4. src/app/api/<slug>/**/route.ts

*scan-plugins.js*

For each route.ts inside a plugin's api/ folder, a wrapper re-exporting only the HTTP verbs actually implemented — GET, POST, PUT, DELETE or PATCH.

**Scanner:** `scan-plugins.js` · **Kind:** routing

**Consumers:** Next.js route handlers, fetch calls from plugin UI

**Produces:** `export { GET, POST } from '@/plugins/<folder>/api/...'`

Tags: `#routing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #46 (ordinal 4), created 2026-11-09.*

---

### 5. src/app/[locale]/admin/<slug>/page.tsx

*scan-plugins.js*

Admin page wrappers are written into the locale-scoped admin tree, skipping the admin/api subfolder so admin API handlers do not become pages.

**Scanner:** `scan-plugins.js` · **Kind:** routing

**Consumers:** admin sidebar and pages

**Produces:** `export { default } from '@/plugins/<folder>/admin/page'`

Tags: `#routing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #47 (ordinal 5), created 2026-11-09.*

---

### 6. src/app/api/admin/<slug>/**/route.ts

*scan-plugins.js*

Admin API handlers get their own wrappers under the admin API prefix, mirroring the public plugin API tree one level deeper.

**Scanner:** `scan-plugins.js` · **Kind:** routing

**Consumers:** admin client mutations

**Produces:** `export { GET, POST, PUT, DELETE } from '@/plugins/<folder>/admin/api/...'`

Tags: `#routing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #48 (ordinal 6), created 2026-11-09.*

---

### 7. src/lib/widgets/_generated-registry.ts

*scan-plugins.js*

The client-side widget registry: a map from kebab-case widget key to a dynamic import, label, description, default zone, default spans and settings schema. Independent widgets from src/widgets and plugin widgets are merged into one map.

**Scanner:** `scan-plugins.js` · **Kind:** registry

**Consumers:** WidgetRenderer, admin widget palette, drag-and-drop editor

**Produces:** `widgetRegistry with dynamic() imports and per-widget ssr flags`

Tags: `#widget`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #49 (ordinal 7), created 2026-11-09.*

---

### 8. src/lib/widgets/_generated-metadata.ts

*scan-plugins.js*

A metadata-only twin of the widget registry with no component imports, so server routes can read widget labels and defaults without pulling client code into the server bundle.

**Scanner:** `scan-plugins.js` · **Kind:** registry

**Consumers:** server components, admin page previews, sitemap generation

**Produces:** `widgetMetadata + widgetKeys`

Tags: `#widget`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #50 (ordinal 8), created 2026-11-09.*

---

### 9. src/lib/widgets/_generated-header-widgets.ts

*scan-plugins.js*

Plugins that ship a header-widget.tsx get an entry here, letting a plugin inject an icon or control into the site header without editing core layout code.

**Scanner:** `scan-plugins.js` · **Kind:** registry

**Consumers:** src/layouts/default/Header.tsx

**Produces:** `headerWidgets: { folder, component }[]`

Tags: `#widget`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #51 (ordinal 9), created 2026-11-09.*

---

### 10. src/lib/withdrawal/_generated-policies.ts

*scan-plugins.js*

The per-plugin privacy policy manifest. Each plugin declares retain, retain-via-parent, delete or custom for every model that references a user. A missing policy file fails the build.

**Scanner:** `scan-plugins.js` · **Kind:** policy

**Consumers:** executeWithdrawalPhase2, admin withdrawal audit page

**Produces:** `pluginWithdrawalPolicies: Record<string, WithdrawalPolicyEntry[]>`

Tags: `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #52 (ordinal 10), created 2026-11-09.*

---

### 11. src/i18n/_generated-locales.ts

*scan-plugins.js*

The set of installable locales is derived by intersecting the locale JSON files with the presence of a matching install seed file. Both are required for a language to be offered at /install.

**Scanner:** `scan-plugins.js` · **Kind:** i18n

**Consumers:** next-intl routing, install wizard language picker

**Produces:** `SUPPORTED_LOCALES const + SupportedLocale type`

Tags: `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #53 (ordinal 11), created 2026-11-09.*

---

### 12. src/lib/install/_generated-registry.ts

*scan-plugins.js*

Maps each supported locale to its install seed function and display name, so the install wizard can offer every language with its own seeded boards and menus.

**Scanner:** `scan-plugins.js` · **Kind:** i18n

**Consumers:** src/lib/install/runInstall.ts, /install/setup page

**Produces:** `localeRegistry: Record<string, { displayName, seed }>`

Tags: `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #54 (ordinal 12), created 2026-11-09.*

---

### 13. src/messages/{locale}.json

*scan-plugins.js*

Core and plugin translations are shallow-merged into one bundle per locale and written into the source tree. This is the one generated artifact that mutates tracked files.

**Scanner:** `scan-plugins.js` · **Kind:** i18n

**Consumers:** next-intl message loading at runtime

**Produces:** `merged message bundle per locale`

Tags: `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #55 (ordinal 13), created 2026-11-09.*

---

### 14. src/layouts/_generated.ts

*scan-layouts.js*

Which layout folders exist and which of the three components each one provides. The default folder is validated to contain Header, HomePage and Footer or the build fails.

**Scanner:** `scan-layouts.js` · **Kind:** manifest

**Consumers:** layout-loader.ts, SiteShell

**Produces:** `layoutManifest with per-component presence flags`

Tags: `#layout`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #56 (ordinal 14), created 2026-11-09.*

---

### 15. src/layouts/_component-map.ts

*scan-layouts.js*

The client-side dynamic import map keyed by 'layout/component'. Missing components fall back to the default layout, so a brand can override only the Header and inherit everything else.

**Scanner:** `scan-layouts.js` · **Kind:** registry

**Consumers:** SiteShell, layout-loader.ts

**Produces:** `componentMap: Record<string, ComponentType>`

Tags: `#layout`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #57 (ordinal 15), created 2026-11-09.*

---

### 16. src/themes/_generated.ts

*scan-themes.js*

Which themes exist, with their display name, description and author. The theme selection UI is driven entirely by this manifest.

**Scanner:** `scan-themes.js` · **Kind:** manifest

**Consumers:** theme-provider.tsx, admin theme picker, theme-loader.tsx

**Produces:** `themeManifest: Record<string, ThemeMeta>`

Tags: `#theme`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #58 (ordinal 16), created 2026-11-09.*

---

### 17. public/themes/<theme>.css

*scan-themes.js*

Each theme stylesheet is copied into the public directory so it can be linked directly from the server-rendered layout. Serving a theme is a static asset fetch, not a bundle.

**Scanner:** `scan-themes.js` · **Kind:** asset

**Consumers:** root layout stylesheet link

**Produces:** `copied stylesheet served statically`

Tags: `#theme`

> *Provenance: **RECOVERED** — Atlas research DB, collection `codegen`, record #59 (ordinal 17), created 2026-11-09.*

## 1.5 The ten end-to-end flows

> *Provenance: **RECOVERED** — collection `flows`. Each record is a trace with a phase and the artifact that implements it.*

| Flow | Phase | Artifact |
|---|---|---|
| **Install state gate** | `edge` | `getInstallState()` |
| **Locale is forced from the database** | `edge` | `getSiteLocaleForMiddleware()` |
| **Plugin route gating** | `edge` | `checkPluginBlocked()` |
| **Route resolution** | `routing` | `CustomPage / plugin wrappers` |
| **Server-side data access** | `data` | `prisma singleton` |
| **Widget rendering** | `render` | `widgetRegistry` |
| **Write path and permissions** | `mutation` | `route handlers` |
| **Notification fan-out** | `side-effect` | `notification preferences` |
| **Account withdrawal** | `compliance` | `pluginWithdrawalPolicies` |
| **Build pipeline** | `build` | `npm run build` |

### 1. Install state gate

*src/proxy.ts*

The proxy reads the site_initialized setting and the user count in parallel. Either being satisfied means 'installed'; only both failing means the install wizard is shown. The result is cached in-process so this query runs once per server lifetime.

**Phase:** `edge` · **Artifact:** `getInstallState()`

Tags: `#middleware`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #83 (ordinal 1), created 2026-11-09.*

---

### 2. Locale is forced from the database

*src/proxy.ts → next-intl*

The proxy overwrites the NEXT_LOCALE cookie with the database site_locale before calling the next-intl middleware, and again on the response so the browser stays in sync. A user cannot drift the site language by changing browser headers.

**Phase:** `edge` · **Artifact:** `getSiteLocaleForMiddleware()`

Tags: `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #84 (ordinal 2), created 2026-11-09.*

---

### 3. Plugin route gating

*src/proxy.ts → /api/settings/plugin-status*

For every plugin slug in the manifest, the proxy checks whether the request path belongs to that plugin and then asks an internal endpoint whether the plugin is enabled. A disabled plugin's page is rewritten to /not-found and its API returns 404 with a JSON error.

**Phase:** `edge` · **Artifact:** `checkPluginBlocked()`

Tags: `#middleware`, `#performance risk`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #85 (ordinal 3), created 2026-11-09.*

---

### 4. Route resolution

*src/app/[locale]/*

Next matches explicit static routes first, then the catch-all [...slug]. The catch-all looks up the joined slug in the WidgetPage table; a hit renders the widget grid, a miss renders 404. Plugin routes match earlier because their wrappers are explicit segments.

**Phase:** `routing` · **Artifact:** `CustomPage / plugin wrappers`

Tags: `#routing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #86 (ordinal 4), created 2026-11-09.*

---

### 5. Server-side data access

*src/lib/prisma.ts*

Pages are async server components that call Prisma directly. There is no API round-trip for reads on the server side. Next.js caches and deduplicates identical queries within a render pass.

**Phase:** `data` · **Artifact:** `prisma singleton`

Tags: `#data`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #87 (ordinal 5), created 2026-11-09.*

---

### 6. Widget rendering

*src/lib/widgets/renderer.tsx*

WidgetRenderer reads the active PageWidget rows for a zone, looks each widgetKey up in the generated registry, and renders the dynamically imported component with its JSON settings as props. An unknown key renders nothing rather than throwing.

**Phase:** `render` · **Artifact:** `widgetRegistry`

Tags: `#widget`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #88 (ordinal 6), created 2026-11-09.*

---

### 7. Write path and permissions

*src/app/api/**/route.ts*

Write paths are API route handlers that resolve the session, check role and per-board permission flags, run a sanitiser over rich text, then perform the Prisma mutation. Permission checks live in the handler, not in the component, so they cannot be bypassed by calling the API directly.

**Phase:** `mutation` · **Artifact:** `route handlers`

Tags: `#mutation`, `#authorization`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #89 (ordinal 7), created 2026-11-09.*

---

### 8. Notification fan-out

*src/lib/notification.ts*

src/lib/notification.ts decides which recipients should be notified based on the event and each user's NotificationPreference flags, writes Notification rows, and dispatches email through nodemailer where the email channel is enabled.

**Phase:** `side-effect` · **Artifact:** `notification preferences`

Tags: `#events`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #90 (ordinal 8), created 2026-11-09.*

---

### 9. Account withdrawal

*src/lib/withdrawal/execute.ts*

Phase 1 runs in a single transaction: the User row is anonymised with a random token (not the user id, which would leak signup order), OAuth accounts are unlinked, and a withdrawal job is written. Phase 2 walks the generated policy manifest and batch-deletes rows, invoking custom handlers where declared.

**Phase:** `compliance` · **Artifact:** `pluginWithdrawalPolicies`

Tags: `#compliance`, `#cron`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #91 (ordinal 9), created 2026-11-09.*

---

### 10. Build pipeline

*package.json scripts*

npm run build runs scan-plugins, scan-layouts, scan-themes, the no-cookie-consent guard, prisma generate and next build — in that order. The generated artifacts must exist before TypeScript type-checking, which is why they are produced by scripts rather than by a bundler plugin.

**Phase:** `build` · **Artifact:** `npm run build`

Tags: `#build`

> *Provenance: **RECOVERED** — Atlas research DB, collection `flows`, record #92 (ordinal 10), created 2026-11-09.*

## 1.6 Reading a request, with the repository open

> *Provenance: **REGENERATED** — authored 2026-12-07 from `nexibase/nexibase@f130490`; every line number below was extracted by `build/verify_repo.py`.*

The Atlas describes the request path conceptually. This is the same path with the files open, so a fork author can set breakpoints in the right places.

**Step 1 — the proxy gate.** `src/proxy.ts` (222 lines) is the only middleware in the application. It imports the Prisma client directly (`src/proxy.ts:5`), which is why the middleware must run on the Node runtime rather than the Edge runtime. It resolves install state from the `site_initialized` setting and the user count (`src/proxy.ts:24`), caches the result in a module-level variable, and only then runs the next-intl negotiator.

**Step 2 — the per-plugin HTTP callback.** Before a request reaches a plugin route, the proxy asks the application itself whether that plugin is enabled:

```ts
src/proxy.ts:112
const res = await fetch(`${baseUrl}/api/settings/plugin-status?folder=${folder}`, { ... })
```

That is one internal HTTP round trip per plugin folder per request. With five plugin folders it is up to five self-calls before the request is even routed — the single biggest latency liability in the hot path, and the subject of recommendation R06.

**Step 3 — route resolution.** `src/app/[locale]/` holds the real route tree. Plugin routes are not hand-written: the scanner copies `src/plugins/<slug>/routes/page.tsx` into `src/app/[locale]/<slug>/page.tsx` as a thin wrapper. That is why deleting a plugin folder and rebuilding removes the route cleanly.

**Step 4 — data access.** Server components call `src/lib/prisma.ts` directly. There is no repository layer and no query builder abstraction: `prisma.post.findMany(...)` appears inside page components. Fast to write, expensive to port — see R03.

**Step 5 — the write path.** `src/app/api/**/route.ts` handlers own permissions and mutations. The Atlas's flow record for this phase is explicit that authorization is enforced per-handler rather than centrally.

**Step 6 — the compile step, in the order `npm` actually runs it.** From `package.json`:

```text
"dev"    = "node scripts/scan-plugins.js && node scripts/scan-layouts.js && node scripts/scan-themes.js && prisma generate && next dev --turbopack"
```
```text
"build"  = "node scripts/scan-plugins.js && node scripts/scan-layouts.js && node scripts/scan-themes.js && node scripts/check-no-cookie-consent.cjs && prisma generate && next build"
```

Three consequences follow, and all three bite a fork:

- The scanners run **before** `prisma generate`, so a plugin schema error surfaces as a Prisma validation failure, not a TypeScript error.
- `check-no-cookie-consent.cjs` is a guard, not a linter: the build fails if the removed cookie-consent feature is reintroduced. A fork that wants cookie consent must delete the guard deliberately.
- `postinstall` runs the same scanners, so `npm install` on a clean clone already dirties the working tree with generated files.

## 1.7 What the Atlas does not say, and a fork author should know

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: repository inspection at `f130490`: `src/features/`, `src/widgets/`, `docs/`, `deploy/`.*

- **Core features are not plugins.** `src/features/` contains `boards`, `contents`, `faqs` and `policies` — four product surfaces that live outside the plugin folder and therefore cannot be disabled from the admin. The Atlas's plugin inventory calls them "always-on core"; the repository confirms the mechanism.
- **Widgets are split in two.** `src/widgets/` holds core widgets (13 `.tsx` files at `f130490`) that are always registered; plugin widgets live in `src/plugins/<slug>/widgets/` and are registered only while the plugin is enabled. A rebrand that deletes "the demo widgets" is deleting from the first group.
- **The repository is bilingual by default.** `AGENTS.md`, code comments and parts of the README are Korean. `scripts/extract-korean-comments.js` and `scripts/apply-korean-translations.js` exist to manage that. This is a real onboarding cost for a non-Korean team and is the practical root of finding F05.
- **Operator tooling ships in the tree.** `deploy/home/` is the maintainer's own deployment and audit harness. Its README and `AGENTS.md` both say not to run it for ordinary installs — a fork should delete the directory (runbook step 19).

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-02-plugin-system-md"></a>

<!-- ===== file: 02-plugin-system.md ===== -->

# 02 · The Plugin System

Convention over configuration — and the exact shape of the contract.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **RECOVERED** — the section lede below is the Atlas page lede, recovered from `src/pages/Plugins.tsx` in the site bundle.*

A NexiBase plugin is a folder. One file is mandatory (`plugin.ts`), one more is mandatory-but-may-be-empty (`withdrawal-policy.ts`), and eleven more are optional capabilities that the scanner detects by file existence. The contract is deliberately loose: no manifest schema, no package.json, no lifecycle hooks, no dependency isolation. What you gain is extraordinary reach for the effort — what you give up is versioning, isolation and a real public API surface.

## 2.1 The contract, file by file

> *Provenance: **RECOVERED** — collection `plugin-anatomy`, 14 records. `plugin.ts` and `withdrawal-policy.ts` are required; the other twelve are optional and detected by file existence.*

| # | File | Required? | Kind |
|---|---|---|---|
| 1 | `plugin.ts` | required | metadata |
| 2 | `schema.prisma` | optional | schema |
| 3 | `schema.user.prisma` | optional | schema |
| 4 | `routes/` | optional | routing |
| 5 | `api/` | optional | routing |
| 6 | `admin/` | optional | admin |
| 7 | `admin/menus.ts` | optional | admin |
| 8 | `widgets/` | optional | widget |
| 9 | `menus/header.ts · menus/footer.ts` | optional | menu |
| 10 | `header-widget.tsx` | optional | widget |
| 11 | `locales/{locale}.json` | optional | i18n |
| 12 | `withdrawal-policy.ts` | required (may be empty) | compliance |
| 13 | `components/ · lib/` | optional | internal |
| 14 | `src/plugins/shop (git submodule)` | distribution | distribution |

### 1. plugin.ts

*required*

The only file that is truly required to identify a plugin. It declares the plugin's identity and its default on/off state. Everything else about a plugin is discovered by file existence.

**Status:** required · **Kind:** metadata

**Example path:** `src/plugins/polls/plugin.ts`

The scanner does NOT import this file. It reads the source as text and matches fields with regular expressions such as name:\s*['"`]...['"`]. A plugin without a plugin.ts is skipped with a warning.

```ts
export default {
  name: 'Polls',
  slug: 'polls',
  version: '1.0.0',
  author: 'nexibase',
  authorDomain: 'https://nexibase.com',
  repository: 'https://github.com/nexibase/...',
  description: 'Community polls',
  defaultEnabled: true,
  myPageMenus: [
    { label: 'My Polls', icon: 'BarChart3', subPath: 'polls' },
  ],
}"
```

Tags: `#required`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #60 (ordinal 1), created 2026-11-09.*

---

### 2. schema.prisma

*optional*

Prisma models contributed by this plugin. Always merged into the generated schema even when the plugin is disabled, so that enabling and disabling never destroys data and never requires a migration.

**Status:** optional · **Kind:** schema

**Example path:** `src/plugins/polls/schema.prisma`

Copied verbatim into prisma/schema.prisma under a '// ======= Plugin: <folder> =======' banner. Model names must be unique across the core and every plugin — there is no prefixing.

```ts
model Poll {
  id        Int      @id @default(autoincrement())
  question  String   @db.VarChar(500)
  options   String   @db.Text
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  votes     PollVote[]
  @@map("polls")
}"
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #61 (ordinal 2), created 2026-11-09.*

---

### 3. schema.user.prisma

*optional*

A small snippet declaring this plugin's relations to the core User model. It is spliced into the User model rather than declared from the plugin side, because the relation has to live on the model that owns the foreign key.

**Status:** optional · **Kind:** schema

**Example path:** `src/plugins/polls/schema.user.prisma`

Injected into the core User model immediately before its @@index([email]) block via a literal string replacement. If the core schema is edited and that index disappears, plugin relations vanish silently.

```ts
polls      Poll[]
pollVotes   PollVote[]
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #62 (ordinal 3), created 2026-11-09.*

---

### 4. routes/

*optional*

Public page components for the plugin. The folder mirrors the URL shape you want: page.tsx at the root becomes /<slug>, [id]/page.tsx becomes /<slug>/[id].

**Status:** optional · **Kind:** routing

Mirrored into src/app/[locale]/<slug>/ by the scanner, which writes one-line re-export wrappers. The plugin never touches the App Router tree itself.

```ts
routes/
  page.tsx          ->  /<slug>
  [id]/page.tsx     ->  /<slug>/[id]
  [id]/vote/page.tsx->  /<slug>/[id]/vote
  create/page.tsx   ->  /<slug>/create
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #63 (ordinal 4), created 2026-11-09.*

---

### 5. api/

*optional*

Public API endpoints for the plugin, with the same folder-to-URL mirroring as routes. The scanner detects which HTTP verbs each route.ts exports and re-exports only those.

**Status:** optional · **Kind:** routing

Mirrored into src/app/api/<slug>/. Because wrappers only re-export verbs actually present, a route.ts with no exported GET simply has no GET — a small but real safety property.

```ts
api/
  route.ts            ->  /api/<slug>
  [id]/route.ts       ->  /api/<slug>/[id]
  [id]/vote/route.ts ->  /api/<slug>/[id]/vote
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #64 (ordinal 5), created 2026-11-09.*

---

### 6. admin/

*optional*

The plugin's admin surface: a page at the root plus optional nested pages, and an api/ subfolder for privileged operations.

**Status:** optional · **Kind:** admin

Admin pages are wrapped into the locale-scoped admin tree; admin/api is wrapped into /api/admin/<slug>. Admin API handlers are physically separated from admin pages so the scanner does not mistake one for the other.

```ts
admin/
  page.tsx        ->  /admin/<slug>
  [id]/page.tsx   ->  /admin/<slug>/[id]
  api/route.ts    ->  /api/admin/<slug>
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #65 (ordinal 6), created 2026-11-09.*

---

### 7. admin/menus.ts

*optional*

The entries a plugin contributes to the admin sidebar. Parsed by executing the exported array literal, so it is a real runtime value rather than a regex approximation.

**Status:** optional · **Kind:** admin

**Example path:** `src/plugins/polls/admin/menus.ts`

Parsed by slicing the source after 'export default' and evaluating it with new Function('return ' + arrayStr). It supports nested children and an isGroup flag for collapsible sidebar sections.

```ts
export default [
  { label: 'Poll Management', icon: 'BarChart3', path: '/admin/polls' },
  { label: 'Categories', icon: 'Folder', path: '/admin/polls/categories', isGroup: true },
]"
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #66 (ordinal 7), created 2026-11-09.*

---

### 8. widgets/

*optional*

Homepage widgets contributed by the plugin. Each widget is a component plus a sibling .meta.ts file describing how it should be placed and configured.

**Status:** optional · **Kind:** widget

The meta file's settingsSchema is extracted by a balanced-brace scanner and JSON-parse with unquoted-key repair. The ssr flag decides whether the widget is dynamically imported with server rendering enabled.

```ts
widgets/
  ActivePoll.tsx        -> the component
  ActivePoll.meta.ts    -> the contract

// ActivePoll.meta.ts
export default {
  title: 'Active Poll',
  description: 'Shows the currently active poll',
  defaultZone: 'center',
  defaultColSpan: 6,
  defaultRowSpan: 1,
  settingsSchema: { limit: 3 },
  ssr: true,
}"
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #67 (ordinal 8), created 2026-11-09.*

---

### 9. menus/header.ts · menus/footer.ts

*optional*

Header and footer menu contributions. Header entries carry a label, icon and sortOrder; footer entries additionally carry a groupName.

**Status:** optional · **Kind:** menu

Both are regex-extracted rather than executed. The URLs are derived from the plugin slug at render time, so a slug override propagates automatically to the menu links.

```ts
// menus/header.ts
export default [
  { label: 'Polls', icon: 'BarChart3', sortOrder: 3 },
]

// menus/footer.ts
export default [
  { groupName: 'Community', label: 'Polls', sortOrder: 2 },
]"
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #68 (ordinal 9), created 2026-11-09.*

---

### 10. header-widget.tsx

*optional*

An optional component rendered inside the site header, letting a plugin surface an icon, a counter or an entry point without modifying core layout code.

**Status:** optional · **Kind:** widget

Collected into a generated header-widget registry and dynamically imported with ssr disabled. The core Header component reads that registry, so a plugin can inject into the header with zero core edits.

```ts
export default function PollHeaderWidget() {
  // renders into the header slot
}"
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #69 (ordinal 10), created 2026-11-09.*

---

### 11. locales/{locale}.json

*optional*

Plugin translations, one file per locale. They are shallow-merged over the core bundle, so a plugin can override a core key — and can silently collide with another plugin's key.

**Status:** optional · **Kind:** i18n

Merged into src/messages/{locale}.json by the scanner, after the core bundle and in plugin-folder order. The merge is a shallow Object.assign, not a deep merge, so nested objects are replaced wholesale.

```ts
{
  "poll": {
    "title": "Poll",
    "vote": "Vote",
    "results": "Results"
  }
}"
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #70 (ordinal 11), created 2026-11-09.*

---

### 12. withdrawal-policy.ts

*required (may be empty)*

Every plugin MUST declare how each of its user-referencing models behaves when a user withdraws. An empty array is valid when the plugin stores no personal data. The build fails if the file is missing.

**Status:** required (may be empty) · **Kind:** compliance

**Example path:** `src/plugins/polls/withdrawal-policy.ts`

Four policies are supported: retain, retain-via-parent, delete and custom (a named handler exported from the plugin's cleanup module). validate-withdrawal-policy.js runs immediately after generation and aborts the build on a missing file.

```ts
export default [
  { model: 'PollVote', policy: 'delete', field: 'userId',
    reason: 'Vote rows are personal data and are removed on withdrawal.' },
  { model: 'Poll', policy: 'retain',
    reason: 'Polls are community content and survive the author leaving.' },
]"
```

Tags: `#required`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #71 (ordinal 12), created 2026-11-09.*

---

### 13. components/ · lib/

*optional*

Private component and helper modules for the plugin. Nothing scans them; they are simply importable by the plugin's own code.

**Status:** optional · **Kind:** internal

This is where plugin-specific code lives, and it is invisible to the compiler — which is exactly the point. It is also why plugin code can freely reach into the host's src/lib imports: there is no boundary enforcing otherwise.

```ts
components/
  PollCard.tsx
  PollResultBar.tsx
lib/
  claude-client.ts
  prompt-builder.ts
```

Tags: `#optional`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #72 (ordinal 13), created 2026-11-09.*

---

### 14. src/plugins/shop (git submodule)

*distribution*

Handy for distributing a plugin as its own repository: git submodule add <url> src/plugins/<name> pins it to a commit and the scanner treats it exactly like an in-tree folder.

**Status:** distribution · **Kind:** distribution

Because the submodule is pinned to one commit of the core, there is no semver contract between plugin and host. The shop plugin is the largest in the ecosystem and the best worked example of the pattern.

```ts
git submodule add https://github.com/nexibase/plugin-shop.git src/plugins/shop
npx prisma db push
npm run dev   # restart so the scanner re-runs
```

Tags: `#distribution`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugin-anatomy`, record #73 (ordinal 14), created 2026-11-09.*

## 2.2 The bundled inventory

> *Provenance: **RECOVERED** — collection `plugins`, 9 records.*

| Plugin | Status | Kind |
|---|---|---|
| **boards** | always-on core | core |
| **contents** | always-on core | core |
| **policies** | always-on core | core |
| **faqs** | always-on core | core |
| **polls** | bundled plugin | bundled |
| **vibe-coding-recipes** | bundled plugin | bundled |
| **countdown-timer** | bundled plugin | bundled |
| **weather-widget** | bundled plugin | bundled |
| **shop** | git submodule | submodule |

### 1. boards

*always-on core*

The board system: unlimited boards, per-board membership flags for list/read/write/comment access, Tiptap posts with image drag-and-drop, threaded comments, reactions, secret posts, pinned notices, gallery views and file attachments.

**Kind:** core · **Status:** always on

Tags: `#boards`, `#posts`, `#comments`, `#reactions`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #74 (ordinal 1), created 2026-11-09.*

---

### 2. contents

*always-on core*

Static content pages addressed by slug, with a public flag and long-form rich content. The simplest possible feature — and a good template for a first plugin.

**Kind:** core · **Status:** always on

Tags: `#content`, `#pages`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #75 (ordinal 2), created 2026-11-09.*

---

### 3. policies

*always-on core*

Legal documents — terms of service, privacy policy — stored with a slug and a version, with exactly one active version per slug. Versioning means a published document is never retroactively edited.

**Kind:** core · **Status:** always on

Tags: `#policies`, `#legal`, `#versioned`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #76 (ordinal 3), created 2026-11-09.*

---

### 4. faqs

*always-on core*

Categorised support articles with helpful/not-helpful feedback and an immutable per-viewer view ledger so view counts cannot be inflated by refreshes.

**Kind:** core · **Status:** always on

Tags: `#faq`, `#support`, `#categories`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #77 (ordinal 4), created 2026-11-09.*

---

### 5. polls

*bundled plugin*

Community polls with multiple-choice voting and result bars. Demonstrates the full plugin surface: its own Prisma models, its own User relations, public routes, admin pages, a homepage widget, a menu entry, locale files and a withdrawal policy.

**Kind:** bundled · **Status:** in tree

Tags: `#schema.prisma`, `#schema.user.prisma`, `#routes/`, `#api/`, `#admin/`, `#widgets/`, `#menus/`, `#locales/`, `#withdrawal-policy.ts`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #78 (ordinal 5), created 2026-11-09.*

---

### 6. vibe-coding-recipes

*bundled plugin*

An AI-generated recipe library with a cron job, prompt builder and validator. The best example of a plugin carrying its own background work — and the clearest example of a plugin introducing a paid third-party dependency (the Anthropic SDK) into the host.

**Kind:** bundled · **Status:** in tree

Tags: `#AI`, `#cron`, `#@anthropic-ai/sdk`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #79 (ordinal 6), created 2026-11-09.*

---

### 7. countdown-timer

*bundled plugin*

A widget-only plugin: a countdown timer with a meta file and nothing else. Proves the convention system degrades gracefully — a plugin can be a single component.

**Kind:** bundled · **Status:** in tree

Tags: `#widget only`, `#no schema`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #80 (ordinal 7), created 2026-11-09.*

---

### 8. weather-widget

*bundled plugin*

A weather widget with locale files for its labels. Another minimal plugin showing that widgets carry their own translations.

**Kind:** bundled · **Status:** in tree

Tags: `#widget only`, `#locales`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #81 (ordinal 8), created 2026-11-09.*

---

### 9. shop

*git submodule*

Full e-commerce: product categories, products, cart, orders, fulfilment with two phases, and payment integration (an Inicis gateway). Distributed as a git submodule so it can be versioned independently.

**Kind:** submodule · **Status:** submodule @ ba99721

**Upstream:** https://github.com/nexibase/plugin-shop

**Repository:** `nexibase/plugin-shop`

Tags: `#commerce`, `#orders`, `#payments`, `#fulfilment`

> *Provenance: **RECOVERED** — Atlas research DB, collection `plugins`, record #82 (ordinal 9), created 2026-11-09.*

## 2.3 The real shape of a plugin, from the repository

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `src/plugins/polls/` at `nexibase/nexibase@f130490` — directory listing and file contents quoted verbatim.*

The Atlas's contract table is abstract. This is what a complete plugin actually looks like on disk. `polls` is the right example because it exercises every capability except the shop submodule.

```text
src/plugins/polls/
├── plugin.ts                  # identity + defaultEnabled (regex-parsed, NOT imported)
├── withdrawal-policy.ts       # REQUIRED, may be an empty array
├── schema.prisma              # plugin-owned models (Poll, PollOption, PollVote)
├── schema.user.prisma         # relation lines injected into the User model
├── routes/page.tsx            # copied to src/app/[locale]/polls/page.tsx
├── api/route.ts               # copied to src/app/api/polls/route.ts
├── admin/page.tsx             # copied to src/app/[locale]/admin/polls/page.tsx
├── admin/menus.ts             # admin sidebar entry (evaluated with new Function)
├── menus/header.ts            # header menu entry, sort: 60
├── widgets/ActivePoll.tsx     # widget component
├── widgets/ActivePoll.meta.ts # widget metadata (zone, span, settings schema)
├── components/                # PollDetail, PollForm, PollResultBar, PollsPage
├── lib/                       # claude-client, prompt-builder
└── locales/en.json, ko.json   # merged into src/messages/*.json
```

Three details are easy to miss and expensive to get wrong:

- `schema.user.prisma` contains **only relation lines**, not a `model User {}` block. The scanner splices those lines into the core `User` model immediately before its `@@index([email])` anchor (`scripts/scan-plugins.js:589`).
- `admin/menus.ts` and `withdrawal-policy.ts` are read as **text and evaluated with `new Function(...)`** (`scripts/scan-plugins.js:138`), not imported as modules. That is the supply-chain risk in finding F02.
- `widgets/ActivePoll.meta.ts` is the only thing the widget registry reads; the component is imported lazily by the generated registry.

```ts
export default {
  name: 'Polls',
  description: 'Community polls with AI generation and voting',
  version: '1.0.0',
  author: 'nexibase',
  authorDomain: 'https://nexibase.com',
  repository: '',
  slug: 'polls',
  defaultEnabled: true,
}
```

```ts
export default {
  ssr: true,
  title: 'Latest Posts',
  defaultZone: 'center',
  defaultColSpan: 2,
  defaultRowSpan: 2,
  settingsSchema: { limit: 6 },
}
```

```ts
export default [
  { model: 'Poll',     policy: 'retain', field: 'authorId',
    reason: '공개 콘텐츠; User 조인으로 작성자 익명화' },
  { model: 'PollVote', policy: 'retain', field: 'userId',
    reason: '집계 투표 수에 영향; 투표자는 User 조인으로 익명화' },
]
```

## 2.4 Build a plugin from scratch

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: synthesised from the `polls` plugin layout, `scripts/scan-plugins.js` output paths, and `package.json` script wiring at `f130490`.*

This walkthrough is new: the Atlas documents the contract but does not walk through creating a plugin. It produces a working `announcements` plugin with a model, a page, an API route, an admin page, a header menu entry and a widget.

**Step 1 — create the folder and the two mandatory files.**

```bash
mkdir -p src/plugins/announcements/{routes,api,admin,widgets,locales}

cat > src/plugins/announcements/plugin.ts <<'EOF'
export default {
  name: 'Announcements',
  description: 'Site-wide announcements with a dismissible banner',
  version: '1.0.0',
  author: 'your-brand',
  authorDomain: 'https://example.com',
  repository: 'https://github.com/your-brand/plugin-announcements',
  slug: 'announcements',
  defaultEnabled: true,
}
EOF

cat > src/plugins/announcements/withdrawal-policy.ts <<'EOF'
export default [
  { model: 'Announcement', policy: 'delete', field: 'authorId', reason: 'authored content' },
]
EOF
```

The scanner matches fields with regular expressions, so the object literal must stay in this exact `key: 'value'` shape. Reformatting it to double quotes is safe; reformatting it to a `const` spread or a computed property is not — the plugin will register with a blank slug and the build will still pass (finding F01).

**Step 2 — add the models.**

```prisma
// src/plugins/announcements/schema.prisma
model Announcement {
  id        Int      @id @default(autoincrement())
  title     String   @db.VarChar(200)
  body      String   @db.Text
  level     String   @default("info") @db.VarChar(20)
  startsAt  DateTime @default(now())
  endsAt    DateTime?
  authorId  Int
  author    User     @relation("UserAnnouncements", fields: [authorId], references: [id], onDelete: Cascade)

  @@index([level])
  @@index([startsAt])
}

// src/plugins/announcements/schema.user.prisma  (relation lines only)
announcements Announcement[] @relation("UserAnnouncements")
```

**Step 3 — add the user-facing route.** `routes/page.tsx` is copied verbatim into `src/app/[locale]/announcements/page.tsx`, so it must be a valid App Router page:

```tsx
// src/plugins/announcements/routes/page.tsx
import { prisma } from '@/lib/prisma'

export const dynamic = 'force-dynamic'

export default async function AnnouncementsPage() {
  const rows = await prisma.announcement.findMany({
    where: { endsAt: { gte: new Date() } },
    orderBy: { startsAt: 'desc' },
    take: 20,
  })
  return (
    <main className="mx-auto max-w-3xl px-4 py-10">
      <h1 className="mb-6 text-2xl font-semibold">Announcements</h1>
      <ul className="space-y-3">
        {rows.map((a) => (
          <li key={a.id} className="rounded-lg border p-4">
            <div className="text-xs uppercase tracking-wide opacity-60">{a.level}</div>
            <div className="font-medium">{a.title}</div>
          </li>
        ))}
      </ul>
    </main>
  )
}
```

**Step 4 — add the API route.** `api/route.ts` must export the HTTP methods it supports; the scanner detects them with a regex over `export async function <METHOD>`.

```ts
// src/plugins/announcements/api/route.ts
import { NextResponse } from 'next/server'
import { getServerSession } from 'next-auth'
import { authOptions } from '@/lib/auth-options'
import { prisma } from '@/lib/prisma'

export async function GET() {
  const rows = await prisma.announcement.findMany({ take: 50, orderBy: { startsAt: 'desc' } })
  return NextResponse.json(rows)
}

export async function POST(req: Request) {
  const session = await getServerSession(authOptions)
  if (session?.user?.role !== 'admin') {
    return NextResponse.json({ error: 'forbidden' }, { status: 403 })
  }
  const body = await req.json()
  const row = await prisma.announcement.create({ data: body })
  return NextResponse.json(row, { status: 201 })
}
```

**Step 5 — add the admin page and its sidebar entry.** The admin page is copied to `src/app/[locale]/admin/announcements/page.tsx`; the menu file is *evaluated*, not imported, so it must be a plain array literal.

```ts
// src/plugins/announcements/admin/menus.ts
export default [
  { label: 'Announcements', icon: 'Megaphone', path: '/admin/announcements' },
]
```

**Step 6 — add a header menu entry.**

```ts
// src/plugins/announcements/menus/header.ts
export default [
  { label: 'Announcements', path: '/announcements', sort: 55 },
]
```

**Step 7 — add a widget and its metadata.** The component is a normal client component; the `.meta.ts` file is what the admin drag-and-drop editor reads.

```ts
// src/plugins/announcements/widgets/AnnouncementBanner.meta.ts
export default {
  title: 'Announcement Banner',
  defaultZone: 'top',
  defaultColSpan: 12,
  defaultRowSpan: 1,
  settingsSchema: { limit: 3 },
}
```

**Step 8 — add translations, then rebuild.**

```bash
// src/plugins/announcements/locales/en.json
{ "announcements.title": "Announcements" }

npm run dev      # scanners run, prisma generate runs, routes appear
```

At this point the plugin appears in Admin → Plugins, its route is live, its admin page is in the sidebar, its menu entry is sortable in Admin → Menus, and its widget is draggable in the page editor.

## 2.5 Enable and disable semantics

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `src/proxy.ts` plugin gating + `/api/settings/plugin-status` + `src/plugins/_generated.ts` manifest shape at `f130490`.*

Disabling a plugin is a **runtime** state change stored in the generic `Setting`/plugin-state table, not a rebuild. The consequences are asymmetric and worth memorising:

| Action | What changes | Rebuild needed? | Failure mode if forgotten |
|---|---|---|---|
| Disable in Admin → Plugins | `pluginManifest[slug].enabled` flips to false; the proxy rewrites matching paths to `/not-found`; menus and widgets disappear from the registries | No | Direct API calls to `src/app/api/<slug>/**` may still resolve if the handler does not re-check state — the proxy gate is the primary control |
| Change a plugin slug | Route folders are regenerated with the new slug on the next build | Yes | Old URLs 404 until restart; the Atlas risk register calls this out as an ops trap |
| Delete a plugin folder | Scanner no longer emits its manifest entry, routes, schema or widgets | Yes | Orphaned `Setting`/plugin-state rows remain in the database |
| Add a plugin folder | Scanner emits manifest + schema + routes + widgets + locales | Yes (scanners run on `postinstall` and every `dev`/`build`) | Missing `withdrawal-policy.ts` fails the build |

## 2.6 What the scanner emits, mapped to its write calls

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `scripts/scan-plugins.js` — 764 lines, 14 `fs.writeFileSync` call sites at [296, 333, 428, 448, 477, 539, 549, 555, 568, 611, 645, 670, 722, 758].*

| Generated file | Written by | Read by |
|---|---|---|
| `src/plugins/_generated.ts` | `scan-plugins.js` | src/lib/plugins.ts, admin plugin list, proxy plugin blocking |
| `prisma/schema.prisma` | `scan-plugins.js` | prisma generate, prisma migrate, all server code |
| `src/app/[locale]/<slug>/**/page.tsx` | `scan-plugins.js` | Next.js App Router |
| `src/app/api/<slug>/**/route.ts` | `scan-plugins.js` | Next.js route handlers, fetch calls from plugin UI |
| `src/app/[locale]/admin/<slug>/page.tsx` | `scan-plugins.js` | admin sidebar and pages |
| `src/app/api/admin/<slug>/**/route.ts` | `scan-plugins.js` | admin client mutations |
| `src/lib/widgets/_generated-registry.ts` | `scan-plugins.js` | WidgetRenderer, admin widget palette, drag-and-drop editor |
| `src/lib/widgets/_generated-metadata.ts` | `scan-plugins.js` | server components, admin page previews, sitemap generation |
| `src/lib/widgets/_generated-header-widgets.ts` | `scan-plugins.js` | src/layouts/default/Header.tsx |
| `src/lib/withdrawal/_generated-policies.ts` | `scan-plugins.js` | executeWithdrawalPhase2, admin withdrawal audit page |
| `src/i18n/_generated-locales.ts` | `scan-plugins.js` | next-intl routing, install wizard language picker |
| `src/lib/install/_generated-registry.ts` | `scan-plugins.js` | src/lib/install/runInstall.ts, /install/setup page |
| `src/messages/{locale}.json` | `scan-plugins.js` | next-intl message loading at runtime |

The two layout artifacts (`src/layouts/_generated.ts`, `src/layouts/_component-map.ts`) come from `scan-layouts.js` (83 lines) and the two theme artifacts (`src/themes/_generated.ts`, `public/themes/<theme>.css`) from `scan-themes.js` (84 lines). All three scanners are plain Node scripts with no dependencies beyond the standard library — which is exactly why they can run before `npm install` completes.

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-03-data-model-md"></a>

<!-- ===== file: 03-data-model.md ===== -->

# 03 · The Data Model

One MySQL database, two schema sources, merged by string concatenation.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **RECOVERED** — the section lede below is the Atlas page lede, recovered from `src/pages/DataModel.tsx` in the site bundle.*

The core schema lives in `prisma/schema.base.prisma`. Each plugin may contribute models in its own `schema.prisma` and relations to the `User` model in `schema.user.prisma`. `scan-plugins.js` concatenates them into `prisma/schema.prisma` at build time, injecting plugin relations into the `User` model just before its `@@index([email])` block. The result is a single flat Prisma schema that Prisma then generates a typed client from — the plugin boundary is erased at the type level, which is why plugin code can freely query `User`, `Board` and `Post`.

## 3.1 The merge, in the scanner's own words

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `scripts/scan-plugins.js:560-612` at `nexibase/nexibase@f130490`, quoted verbatim.*

The Atlas describes the merge accurately but briefly. The implementation is worth reading in full, because three separate failure modes live in these fifty lines.

```js
function mergeSchemas(plugins) {
  let baseSchema = ''
  if (fs.existsSync(SCHEMA_BASE)) {
    baseSchema = fs.readFileSync(SCHEMA_BASE, 'utf-8')
  } else {
    const currentSchema = path.join(__dirname, '..', 'prisma', 'schema.prisma')
    if (fs.existsSync(currentSchema)) {
      baseSchema = fs.readFileSync(currentSchema, 'utf-8')
      fs.writeFileSync(SCHEMA_BASE, baseSchema, 'utf-8')
      console.log(`[scan-plugins] Created ${SCHEMA_BASE} from existing schema.prisma`)
    }
  }

  // 플러그인 schema.user.prisma에서 User 관계 수집
  const userRelations = []
  for (const p of plugins) {
    if (p.hasUserSchema) {
      const userSchemaPath = path.join(PLUGINS_DIR, p.folder, 'schema.user.prisma')
      const content = fs.readFileSync(userSchemaPath, 'utf-8').trim()
      if (content) {
        userRelations.push(`  // plugin: ${p.folder}\n${content.split('\n').map(l => '  ' + l).join('\n')}`)
      }
    }
  }

  // User 모델의 @@index 블록 앞에 플러그인 관계 주입
  if (userRelations.length > 0) {
    const userRelationBlock = `\n${userRelations.join('\n')}\n\n`
    baseSchema = baseSchema.replace(
      /(\n  @@index\(\[email\]\))/,
      `${userRelationBlock}$1`
    )
  }
```

The three failure modes:

- **The anchor is load-bearing.** The injection regex matches `\n  @@index([email])` — exactly two spaces of indentation. Reformat `schema.base.prisma`, or remove that index, and every plugin relation silently disappears from the generated `User` model. Prisma will then fail with a confusing "relation field does not exist" error inside the *plugin's* schema, not in the file that actually changed. The Atlas flags this in `models` #1.
- **The merge is string concatenation, not parsing.** Plugin schemas are appended with a `// ======= Plugin: <folder> =======` banner. There is no namespace, no prefix, no ownership record. Two plugins that both declare `model Setting` produce a duplicate-model error with no indication of which plugin owns which — the Atlas's risk #12.
- **The generated file is gitignored but written into the source tree.** `.gitignore` lists `/prisma/schema.prisma`, `/src/plugins/_generated.ts`, the three widget registries, the withdrawal manifest, the locale registry and the merged `src/messages/*.json`. A clean clone therefore has no schema until a scanner runs — which is why `postinstall` runs them.

## 3.2 The 24 core models

> *Provenance: **RECOVERED** — collection `models`, 24 records, each with its field list, relations and indexes. Fields are reproduced exactly as the Atlas records them.*

| Group | Models | Members |
|---|---|---|
| **Identity & auth** | 5 | User, Account, UserAddress, WithdrawalJob, LoginAttempt |
| **Community content** | 5 | Board, Post, PostAttachment, Comment, Reaction |
| **Messaging & notifications** | 4 | Conversation, Message, Notification, NotificationPreference |
| **Site composition** | 4 | Setting, Menu, WidgetPage, PageWidget |
| **Content & legal** | 4 | Content, Policy, FaqCategory, Faq |
| **Support ledgers** | 2 | FaqFeedback, FaqView |

### 1. User

*users*

The identity root. Carries both a numeric primary key and a separate UUID used for public profile URLs, so sequential ids are never exposed. Role, status and level live here alongside plugin-injected relation lists.

Plugin relations (polls, pollVotes, shop models, and so on) are injected into this model at build time by the scanner. The @@index([email]) marker is the anchor point for that injection — remove it and plugin relations silently disappear.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `uuid` | `String @unique` | public identifier, used in profile URLs |
| `email` | `String @unique` | unique, nullable only via anonymisation |
| `nickname` | `String @unique` | unique, 100 chars |
| `password` | `String?` | bcryptjs hash, null for social-only accounts |
| `image` | `String?` | avatar URL; the admin logo lives here |
| `role` | `String` | 'user' \| 'operator' \| 'admin' |
| `status` | `String` | 'active' \| 'inactive' \| 'banned' \| 'withdrawn' |
| `level` | `Int` | user level, surfaced in the session |
| `provider / providerId` | `String?` | last social provider used |
| `emailVerified / lastLoginAt / lastLoginIp` | `DateTime? / String?` | audit fields |
| `deletedAt / adminNote` | `DateTime? / String?` | soft delete plus private admin note |

**Relations** — `Account[] (oauth links)`, `Post[] / Comment[] / Reaction[]`, `Conversation[] (two named relations)`, `Message[] (sender)`, `Notification[] / NotificationPreference?`, `UserAddress[]`, `WithdrawalJob[]`

**Indexes** — `@@index([email])`, `@@index([status])`, `@@index([createdAt])`, `@@index([deletedAt])`

Tags: `#identity`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #93 (ordinal 1), created 2026-11-09.*

---

### 2. Account

*accounts*

OAuth account links for social sign-in, with the provider token set stored alongside. A compound unique on provider plus providerAccountId prevents duplicate social accounts.

Rows are deleted in withdrawal phase 1, inside the same transaction that anonymises the User, so a withdrawn account cannot be re-linked by a later social login.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `userId` | `Int` | FK to users, cascade delete |
| `type / provider` | `String` | 'oauth' \| 'credentials' plus provider name |
| `providerAccountId` | `String` | provider's own user id |
| `refresh_token / access_token / id_token` | `String?` | provider credentials |
| `expires_at / scope / token_type / session_state` | `Int? / String?` | provider metadata |

**Relations** — `User user (cascade)`

**Indexes** — `@@unique([provider, providerAccountId])`, `@@index([userId])`

Tags: `#identity`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #94 (ordinal 2), created 2026-11-09.*

---

### 3. UserAddress

*user_addresses*

Shipping addresses with a recipient name and phone, plus a per-user default flag and an index supporting the default lookup.

Contains obvious personal data. Any plugin or fork that adds an address-shaped model must declare a delete policy for it, or the data survives a withdrawal request.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `userId` | `Int` | FK to users, cascade delete |
| `name / recipientName / recipientPhone` | `String` | personal data — must be covered by the withdrawal policy |
| `zipCode / address / addressDetail` | `String` | postal data |
| `isDefault` | `Boolean` | default address flag |

**Relations** — `User user (cascade)`

**Indexes** — `@@index([userId])`, `@@index([userId, isDefault])`

Tags: `#identity`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #95 (ordinal 3), created 2026-11-09.*

---

### 4. Board

*boards*

A discussion space. Each board carries its own permission flags, display mode, sort order, per-page size and a denormalised post count.

Four boolean flags is a coarse permission model. It cannot express 'moderators of this board' or 'members approved in the last 30 days'. If you need board-scoped roles, this is the first thing to redesign.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `slug` | `String @unique` | unique public identifier |
| `name / description / category` | `String` | display metadata |
| `listMemberOnly / readMemberOnly / writeMemberOnly / commentMemberOnly` | `Boolean` | the entire permission model — four booleans |
| `useComment / useReaction / useFile / useSecret` | `Boolean` | feature toggles per board |
| `postsPerPage / sortOrder / displayType` | `Int / String` | list presentation |
| `postCount / isActive / showPostNumber` | `Int / Boolean` | denormalised counters and flags |

**Relations** — `Post[]`

**Indexes** — `@@index([slug])`, `@@index([category])`, `@@index([isActive])`

Tags: `#community`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #96 (ordinal 4), created 2026-11-09.*

---

### 5. Post

*posts*

A board post with long-form rich text. Carries denormalised counters for views, likes and comments alongside a published status, notice flag and secret flag.

The @@fulltext index is a MySQL-only feature and the reason the search engine cannot be moved to Postgres without a rewrite.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `boardId / authorId` | `Int` | FKs, both cascade delete |
| `title` | `String` | 200 chars |
| `content` | `String @db.LongText` | LongText — Tiptap JSON or HTML |
| `status / isNotice / isSecret` | `String / Boolean` | visibility |
| `viewCount / likeCount / commentCount` | `Int` | denormalised counters |
| `ip` | `String?` | author IP for moderation |

**Relations** — `Board board (cascade)`, `User author (cascade)`, `Comment[] / Reaction[]`, `PostAttachment[]`

**Indexes** — `@@index([boardId])`, `@@index([authorId])`, `@@index([status])`, `@@index([createdAt])`, `@@fulltext([title, content])`

Tags: `#community`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #97 (ordinal 5), created 2026-11-09.*

---

### 6. PostAttachment

*post_attachments*

A file attached to a post, with both the original filename and the stored on-disk name, plus a thumbnail path for images and a download counter.

filePath is a relative filesystem path. Making uploads portable to S3 requires changing this column's meaning and the code that resolves it — see the StorageDriver recommendation.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `postId` | `Int` | FK to posts, cascade delete |
| `filename / storedName / filePath` | `String` | original name, generated name, relative path |
| `fileSize / mimeType` | `Int / String` | metadata |
| `downloadCount / sortOrder / thumbnailPath` | `Int / String?` | counter, ordering, thumbnail |

**Relations** — `Post post (cascade)`

**Indexes** — `@@index([postId])`

Tags: `#community`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #98 (ordinal 6), created 2026-11-09.*

---

### 7. Comment

*comments*

A comment with one level of threading through parentId, a secret flag for private replies, and denormalised like counts.

Only a single level of nesting is modelled — parentId points at a comment, and replies to replies are siblings rather than nested children. Deeper threads flatten out.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `postId / authorId` | `Int` | FKs, both cascade delete |
| `parentId` | `Int?` | self relation, cascade delete |
| `content` | `String @db.Text` | Text — sanitised on write |
| `status / isSecret / likeCount / ip` | `String / Boolean / Int` | visibility and counters |

**Relations** — `Post post (cascade)`, `User author (cascade)`, `Comment parent / Comment[] replies`, `Reaction[]`

**Indexes** — `@@index([postId])`, `@@index([authorId])`, `@@index([parentId])`, `@@index([createdAt])`

Tags: `#community`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #99 (ordinal 7), created 2026-11-09.*

---

### 8. Reaction

*reactions*

A single reaction type from one user on one post or comment. Two compound unique constraints enforce one reaction per type per target.

Because postId and commentId are nullable, SQL unique semantics treat NULL as distinct — a user can in principle insert duplicate reactions on the same target before the application layer deduplicates. A partial unique index would be correct.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `userId` | `Int` | FK to users, cascade delete |
| `postId / commentId` | `Int?` | exactly one of the two is set |
| `type` | `String` | 'like' \| 'heart' \| ... 20 chars |

**Relations** — `User user (cascade)`, `Post? post (cascade)`, `Comment? comment (cascade)`

**Indexes** — `@@unique([userId, postId, type])`, `@@unique([userId, commentId, type])`, `@@index([postId])`, `@@index([commentId])`

Tags: `#community`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #100 (ordinal 8), created 2026-11-09.*

---

### 9. Conversation

*conversations*

A one-to-one message thread between two users. Addressed publicly by a UUID rather than its numeric id, and carries separate read timestamps and hide timestamps per side.

The design here is genuinely good: UUID URLs prevent enumeration, read state is per-side, and hiding is per-viewer rather than destructive.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `uuid` | `String @unique` | public thread identifier used in URLs |
| `user1Id / user2Id` | `Int` | two named relations to users |
| `lastMessageAt` | `DateTime?` | drives conversation list ordering |
| `user1LastReadAt / user2LastReadAt` | `DateTime?` | per-side read receipts |
| `user1HiddenAt / user2HiddenAt` | `DateTime?` | per-viewer hide, auto-restored on new message |

**Relations** — `User user1 / user2 (named relations, cascade)`, `Message[]`

**Indexes** — `@@unique([user1Id, user2Id])`, `@@index([user1Id, lastMessageAt])`, `@@index([user2Id, lastMessageAt])`

Tags: `#messaging`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #101 (ordinal 9), created 2026-11-09.*

---

### 10. Message

*messages*

A single message inside a conversation. Ordering is by createdAt, which is the basis for the cursor-based pagination used in the thread view.

No soft-delete or edit-history column. Moderation of direct messages is therefore a hard delete, which is a real operational limitation for moderated communities.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `conversationId / senderId` | `Int` | FKs, both cascade delete |
| `content` | `String @db.Text` | Text |
| `createdAt` | `DateTime` | ordering + pagination cursor |

**Relations** — `Conversation conversation (cascade)`, `User sender (cascade)`

**Indexes** — `@@index([conversationId, createdAt])`, `@@index([senderId])`

Tags: `#messaging`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #102 (ordinal 10), created 2026-11-09.*

---

### 11. Notification

*notifications*

An in-app notification with a type, title, body, optional deep link and a read flag. Soft-deletable so history can be pruned.

The type vocabulary is a string rather than an enum, so plugin-specific notification types can be added without a migration — at the cost of no compile-time safety.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `userId` | `Int` | FK to users, cascade delete |
| `type` | `String` | 'comment' \| 'reply' \| 'mention' \| 'order' \| 'dm' \| ... |
| `title / message` | `String / String` | rendered content |
| `link` | `String?` | deep link target, 500 chars |
| `isRead / deletedAt` | `Boolean / DateTime?` | read state and soft delete |

**Relations** — `User user (cascade)`

**Indexes** — `@@index([userId])`, `@@index([userId, isRead])`, `@@index([createdAt])`

Tags: `#messaging`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #103 (ordinal 11), created 2026-11-09.*

---

### 12. NotificationPreference

*notification_preferences*

One row per user holding per-event, per-channel notification switches. Email switches default to off for social events and on for order status, which reflects a commerce-first product assumption.

Adding a new notification category requires a schema migration because the flags are columns rather than rows. A key-value preferences table would absorb that without a migration.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `userId` | `Int @unique` | unique FK to users, cascade delete |
| `postComment / commentReply / mention / orderStatus` | `Boolean` | in-app channel switches |
| `emailPostComment / emailCommentReply / emailMention / emailOrderStatus / emailDirectMessage` | `Boolean` | email channel switches |

**Relations** — `User user (cascade)`

**Indexes** — `@@unique([userId])`

Tags: `#messaging`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #104 (ordinal 12), created 2026-11-09.*

---

### 13. Setting

*settings*

The platform's key-value store. Holds site metadata, plugin enable flags, plugin slug overrides, theme selection, locale, analytics credentials and verification tokens.

The value column is Text, so structured settings are JSON-encoded strings that must be parsed manually at every call site. Plugin enable flags and slug overrides live here too, which is the root of the 'plugin state is a KV row' problem.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `key` | `String @unique` | unique setting name, 100 chars |
| `value` | `String @db.Text` | everything stored as text — JSON is stringified in the column |

**Indexes** — `@@unique([key])`

Tags: `#site`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #105 (ordinal 13), created 2026-11-09.*

---

### 14. Menu

*menus*

A self-referencing tree of navigation entries with a header/footer position, grouping, icon, target and visibility. Sort order is maintained by a dedicated reorder endpoint.

Menus declared by plugins are inserted into this table on activation and then filtered at render time rather than deleted on deactivation — the same data-preservation principle as the plugin schema.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `parentId` | `Int?` | self relation, cascade delete |
| `position` | `String` | 'header' \| 'footer' |
| `groupName` | `String?` | footer grouping |
| `label / url / icon / target` | `String` | display and link |
| `visibility / isActive / sortOrder` | `String / Boolean / Int` | access and ordering |

**Relations** — `Menu parent / Menu[] children (named 'MenuTree')`

**Indexes** — `@@index([position, sortOrder])`, `@@index([parentId])`

Tags: `#site`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #106 (ordinal 14), created 2026-11-09.*

---

### 15. WidgetPage

*widget_pages*

A page composed of widgets. Carries a layout template and a full set of SEO columns including robots directives, OpenGraph fields and a canonical URL.

Because the slug is what the catch-all route resolves, creating a widget page with the slug 'polls' would shadow a plugin route. Slug collisions across plugin routes, widget pages and content slugs are not centrally validated.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `title / slug` | `String @unique` | unique public slug — this is what [...slug] resolves against |
| `layoutTemplate` | `String` | 'full-width' \| 'minimal' \| 'with-sidebar' |
| `isActive / sortOrder` | `Boolean / Int` | visibility and ordering |
| `seoTitle / seoDescription / seoOgImage / seoOgTitle / seoOgDescription / seoCanonical` | `String?` | full SEO control |
| `seoNoIndex / seoNoFollow` | `Boolean` | robots directives |

**Relations** — `PageWidget[]`

**Indexes** — `@@index([slug])`, `@@index([isActive])`

Tags: `#site`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #107 (ordinal 15), created 2026-11-09.*

---

### 16. PageWidget

*page_widgets*

One widget placed on a page: which widget, in which zone, spanning how many columns, with its own settings blob and ordering.

settings is a Text column holding JSON, matching the Setting model. The grid is 12 columns wide and the layout template decides whether sidebars exist at all.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `pageId` | `Int` | FK to widget_pages, cascade delete |
| `widgetKey` | `String` | kebab-case key into the generated registry |
| `widgetType` | `String` | 'registry' by default; room for other renderers |
| `zone` | `String` | 'top' \| 'center' \| 'bottom' \| 'left' \| 'right' |
| `title / settings` | `String / String?` | display title and JSON settings blob |
| `colSpan / rowSpan / isActive / sortOrder` | `Int / Int / Boolean / Int` | grid placement |

**Relations** — `WidgetPage page (cascade)`

**Indexes** — `@@index([pageId, zone, sortOrder])`

Tags: `#site`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #108 (ordinal 16), created 2026-11-09.*

---

### 17. Content

*contents*

A standalone content page addressed by slug, with a public flag and long-form rich content. The simplest publishing primitive in the system.

Shares the catch-all slug namespace with WidgetPage and plugin routes — three competing sources of truth for the same URL space.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `slug` | `String @unique` | unique public identifier |
| `title / content` | `String / String @db.LongText` | rich text body |
| `isPublic` | `Boolean` | visibility |

**Indexes** — `@@index([slug])`, `@@index([isPublic])`

Tags: `#content`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #109 (ordinal 17), created 2026-11-09.*

---

### 18. Policy

*policies*

A legal document with a slug, a version string and an active flag. Exactly one version per slug is active at a time, so publishing a change supersedes rather than mutates.

This is the model to extend for consent: a versioned document with an activation flag is exactly the shape a GDPR-style consent record needs, plus a per-user acceptance row.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `slug / version` | `String` | compound unique — one document, many versions |
| `title / content` | `String / String @db.LongText` | rich text body |
| `isActive` | `Boolean` | which version is currently in force |

**Indexes** — `@@unique([slug, version])`, `@@index([slug, isActive])`

Tags: `#content`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #110 (ordinal 18), created 2026-11-09.*

---

### 19. FaqCategory

*faq_categories*

A FAQ category with a unique slug and an explicit sort order.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `name / slug` | `String` | unique slug |
| `sortOrder` | `Int` | ordering |

**Indexes** — `@@index([sortOrder])`

Tags: `#content`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #111 (ordinal 19), created 2026-11-09.*

---

### 20. Faq

*faqs*

A single question and answer with view and sentiment counters, a published flag and a category relation.

helpful and notHelpful are counters, but FaqFeedback is the immutable ledger behind them — the counters can be rebuilt from the ledger, which is a nice design.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `question / answer` | `String / String` | 500 chars question, Text answer |
| `categoryId` | `Int` | FK to faq_categories, cascade delete |
| `views / helpful / notHelpful` | `Int` | denormalised counters |
| `published / sortOrder` | `Boolean / Int` | visibility and ordering |

**Relations** — `FaqCategory category (cascade)`, `FaqFeedback[] / FaqView[]`

**Indexes** — `@@index([categoryId])`, `@@index([views])`, `@@index([published])`

Tags: `#content`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #112 (ordinal 20), created 2026-11-09.*

---

### 21. WithdrawalJob

*withdrawal_jobs*

An audit record of one withdrawal attempt: status, attempt count, last error, the user's stated reason and the lifecycle timestamps. Retained indefinitely.

The reason codes are a fixed Korean-market vocabulary. Generalise them into a compliance profile before serving a different audience — and note that the userId itself is retained here even after the User row is anonymised.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `userId` | `Int` | FK to users |
| `status` | `String` | 'pending' \| 'running' \| 'done' \| 'failed' |
| `attempts / lastError` | `Int / String?` | retry accounting |
| `reasonCode / reasonText` | `String?` | 'rarely_used' \| 'no_feature' \| 'moved_service' \| 'privacy' \| 'other' |
| `createdAt / startedAt / completedAt` | `DateTime?` | lifecycle timestamps |

**Relations** — `User user`

**Indexes** — `@@index([status, createdAt])`, `@@index([userId])`, `@@index([status, startedAt])`

Tags: `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #113 (ordinal 21), created 2026-11-09.*

---

### 22. LoginAttempt

*login_attempts*

A record of every sign-in attempt with its outcome and reason, used for rate limiting and for the admin login-log viewer.

Has no retention policy. For a GDPR-shaped deployment this table accumulates personal data indefinitely and would need to be covered by the withdrawal policy.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `email / ip` | `String` | attempted identity and origin |
| `success / reason` | `Boolean / String?` | outcome and failure reason |
| `createdAt` | `DateTime` | timestamp for rate window |

**Indexes** — `@@index([email, createdAt])`, `@@index([ip, createdAt])`

Tags: `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #114 (ordinal 22), created 2026-11-09.*

---

### 23. FaqFeedback

*faq_feedback*

One immutable helpful/not-helpful evaluation per question and per voter key, where the voter key is either a user id or a signed visitor identifier.

The compound unique is what makes feedback once-per-user rather than once-per-click — a small but real correctness detail that most community software gets wrong.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `faqId` | `Int` | FK to faqs, cascade delete |
| `voterKey` | `String` | 64-char hash of user id or signed visitor |
| `userId` | `Int?` | optional FK to users, cascade delete |
| `helpful` | `Boolean` | true = helpful |

**Relations** — `Faq faq (cascade)`, `User? user (cascade)`

**Indexes** — `@@unique([faqId, voterKey])`, `@@index([userId])`

Tags: `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #115 (ordinal 23), created 2026-11-09.*

---

### 24. FaqView

*faq_views*

One recorded view per question and per viewer key. A companion immutable ledger that makes the denormalised views counter trustworthy.

Both ledgers hash the viewer identity rather than storing it raw, which is a deliberate privacy choice worth preserving in a fork.

| Field | Type | Note |
|---|---|---|
| `id` | `Int` | auto-increment PK |
| `faqId` | `Int` | FK to faqs, cascade delete |
| `viewerKey` | `String` | 64-char hash of user id or signed visitor |
| `userId` | `Int?` | optional FK to users, cascade delete |

**Relations** — `Faq faq (cascade)`, `User? user (cascade)`

**Indexes** — `@@unique([faqId, viewerKey])`, `@@index([userId])`

Tags: `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `models`, record #116 (ordinal 24), created 2026-11-09.*

## 3.3 Migration strategy for a fork

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `prisma/migrations/`, `package.json` scripts (`db:setup`, `db:push`, `db:migrate`) and `.gitignore` at `nexibase/nexibase@f130490`.*

This is the part of the Atlas runbook that a fork author most often gets wrong, so it is restated here as a decision table.

| Situation | Command | Why | Risk |
|---|---|---|---|
| First install of a stock fork | `npm run db:setup` → `prisma migrate deploy && prisma generate` | Replays the committed migration history into an empty database | Low |
| You added a plugin model | Edit `src/plugins/<slug>/schema.prisma`, rebuild, then `npx prisma migrate dev --name <change>` | `prisma migrate dev` diffs the *generated* schema against the migration history and writes a new migration | Medium — the migration lands in `prisma/migrations/`, which is shared with upstream |
| You are prototyping and will reset the database | `npm run db:push` | Pushes the generated schema without writing a migration | High — the drift is invisible until the next `migrate deploy` |
| You deleted a plugin | Delete the folder, rebuild, then create a migration that drops the orphaned tables | The scanner no longer emits the plugin's models, so Prisma sees them as removed | High — dropping tables destroys user data; archive first |
| You pulled upstream and the schema changed | `npm install` (runs scanners) → `npm run db:setup` | New upstream migrations are replayed in order | Medium — a local migration with the same timestamp prefix will conflict |

Two rules make this safe in practice:

- **Never edit `prisma/schema.prisma`.** It is generated on every build and gitignored; edits vanish. Edit `schema.base.prisma` (core) or the plugin's `schema.prisma` (plugin).
- **Name plugin models with a prefix.** The scanner provides no namespace. `Poll`, `PollVote` and `PollOption` are safe only because no other plugin claims them. A fork adding `Setting` or `Order` will collide; `Announcement` and `AnnouncementView` will not. This is the cheapest possible mitigation for finding F11 and it costs nothing at design time.

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-04-design-system-md"></a>

<!-- ===== file: 04-design-system.md ===== -->

# 04 · The Design System

Brand lives in three places — and only two of them need a rebuild.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **RECOVERED** — the section lede below is the Atlas page lede, recovered from `src/pages/DesignSystem.tsx` in the site bundle.*

NexiBase separates structure from presentation unusually cleanly. The theme layer is pure CSS custom properties, shipped as a static stylesheet and selected server-side with no flash of unstyled content. The widget layer is a data-driven grid: admins compose pages by dragging components into zones, and the components themselves are registry entries. The layout layer swaps Header, HomePage and Footer as a unit. This is the strongest part of the codebase for white-labeling.

## 4.1 The three places brand lives

| Layer | What it is | Where it lives | Rebuild to change? | Coupling |
|---|---|---|---|---|
| **Theme** | A set of CSS custom properties plus light/dark variants | `src/themes/<name>/theme.css` + `theme.meta.ts` → copied to `public/themes/<name>.css` | Yes (scanner copies the file and regenerates the manifest) | None — the application code does not change |
| **Layout** | Header, HomePage and Footer components swapped as a unit | `src/layouts/<name>/{Header,HomePage,Footer}.tsx` | Yes (scanner regenerates `_component-map.ts`) | Low — missing components fall back to `default` |
| **Content & composition** | Menus, widget pages, settings, policies, translations | Database rows (`Menu`, `WidgetPage`, `PageWidget`, `Setting`, `Policy`) + `src/locales/*.json` | No — runtime data, edited in Admin | None |

The Atlas's own summary is the sentence to remember: *brand lives in three places — and only two of them need a rebuild.* The third place, the database, is where most day-to-day customisation happens, and it is the only one a non-developer can reach.

## 4.2 Themes

> *Provenance: **RECOVERED** — collection `layers`, records with ordinals 30–32 (the three built-in themes).*

### 30. default

*built-in theme*

Light, mid-tone and deep palettes built on the same HSL token vocabulary. A brand theme is a new folder, not a code change.

**Palette tokens** — `--background` `#ffffff`, `--foreground` `#0a0a0a`, `--primary` `#171717`, `--muted` `#f5f5f5`

Tags: `#theme`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #40 (ordinal 30), created 2026-11-09.*

---

### 31. cool-blue

*built-in theme*

A cool blue palette with a cyan primary and a slightly larger radius. The canonical example of a brand theme: one CSS file, zero application changes.

**Palette tokens** — `--background` `#f8fafc`, `--foreground` `#0f172a`, `--primary` `#0ea5e9`, `--muted` `#e2e8f0`

Tags: `#theme`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #41 (ordinal 31), created 2026-11-09.*

---

### 32. ocean-blue

*built-in theme*

A deeper ocean blue with a stronger primary. Ships as a third example so the token vocabulary is visibly reusable across palettes.

**Palette tokens** — `--background` `#f0f9ff`, `--foreground` `#082f49`, `--primary` `#0369a1`, `--muted` `#e0f2fe`

Tags: `#theme`

> *Provenance: **RECOVERED** — Atlas research DB, collection `layers`, record #42 (ordinal 32), created 2026-11-09.*

### The token contract

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `src/themes/default/theme.css` at `nexibase/nexibase@f130490` — 32 custom properties in `:root` and `.dark`.*

A theme is valid if it defines these properties. Nothing else in the application needs to know the theme exists: the scanner copies `theme.css` to `public/themes/<name>.css`, adds an entry to `src/themes/_generated.ts`, and the admin picker reads that manifest.

| Token group | Properties |
|---|---|
| Surfaces | `--background`, `--card`, `--popover`, `--muted`, `--secondary`, `--accent` |
| Text | `--foreground`, `--card-foreground`, `--popover-foreground`, `--muted-foreground`, `--secondary-foreground`, `--accent-foreground`, `--primary-foreground` |
| Brand | `--primary`, `--primary-foreground`, `--destructive`, `--ring`, `--radius` |
| Lines | `--border`, `--input` |
| Charts | `--chart-1` … `--chart-5` |
| Sidebar | `--sidebar`, `--sidebar-foreground`, `--sidebar-primary`, `--sidebar-primary-foreground`, `--sidebar-accent`, `--sidebar-accent-foreground`, `--sidebar-border`, `--sidebar-ring` |

```css
/* src/themes/<brand>/theme.css */
:root {
  --radius: 0.75rem;
  --background: oklch(0.99 0.003 260);
  --foreground: oklch(0.22 0.02 260);
  --primary: oklch(0.55 0.18 265);
  --primary-foreground: oklch(0.99 0.003 260);
  /* …the rest of the token set… */
}

.dark {
  --background: oklch(0.18 0.02 260);
  --foreground: oklch(0.96 0.005 260);
  --primary: oklch(0.72 0.15 265);
  /* …the rest of the token set… */
}
```

```ts
// src/themes/<brand>/theme.meta.ts
export default {
  name: 'Acme Brand',
  description: 'Acme light/dark theme',
  author: 'acme',
}
```

Two practical notes that the Atlas compresses into a single line:

- `theme.css` must contain **both** `:root` and `.dark` blocks. A theme with only `:root` will render, but dark mode will fall back to whatever the previous theme left in the cascade.
- `custom.css` is the escape hatch for per-customer tweaks: it is loaded after the theme sheet, requires no rebuild, and is the correct place for a one-off override that does not deserve a whole theme. `src/app/custom.example.css` is the template.

## 4.3 Layouts

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `scripts/scan-layouts.js` (83 lines) and `src/layouts/_component-map.ts` at `nexibase/nexibase@f130490`.*

The layout scanner is the smallest of the three and the easiest to reason about. It walks `src/layouts/*/`, finds folders containing `Header.tsx`, `HomePage.tsx` and `Footer.tsx`, and emits a client-side dynamic-import map:

```ts
// AUTO-GENERATED by scripts/scan-layouts.js — do not edit manually
export const componentMap: Record<string, ComponentType<any>> = {
  'default/Header': dynamic(() => import('@/layouts/default/Header')),
  'default/HomePage': dynamic(() => import('@/layouts/default/HomePage')),
  'default/Footer': dynamic(() => import('@/layouts/default/Footer'))
}
```

Three consequences for a white-label fork:

- **Override granularity is per component, not per layout.** A brand folder that ships only `Header.tsx` is valid; `HomePage` and `Footer` fall back to `default`. That is why the Atlas calls overriding just the header "a valid and common pattern".
- **`default` must stay complete.** If `src/layouts/default/` loses one of its three components, the scanner fails the build rather than falling back to nothing.
- **The map is a client component.** Layout selection happens in the browser after hydration of the shell, so the first paint uses the server-rendered default unless the theme/layout is resolved server-side elsewhere. This is a subtle but real flash-of-default-layout risk when swapping layouts at runtime.

## 4.4 Widgets

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `src/lib/widgets/layout-templates.ts`, `src/widgets/LatestPosts.meta.ts` and `src/plugins/polls/widgets/ActivePoll.meta.ts` at `nexibase/nexibase@f130490`.*

Widgets are the composition layer: an admin drags them into zones on a `WidgetPage` row and the renderer instantiates them from a generated registry. The metadata file is the entire contract.

```ts
export default {
  ssr: true,
  title: 'Latest Posts',
  defaultZone: 'center',
  defaultColSpan: 2,
  defaultRowSpan: 2,
  settingsSchema: { limit: 6 },
}
```

| Field | Type | Meaning |
|---|---|---|
| `ssr` | boolean | Whether the widget renders on the server. `false` defers it to the client. |
| `title` | string | Label shown in the admin widget picker. |
| `defaultZone` | `top` \\| `left` \\| `center` \\| `right` \\| `bottom` | Where the widget lands when first added. |
| `defaultColSpan` | number (1–12) | Width in the 12-column grid. |
| `defaultRowSpan` | number | Height in grid rows. |
| `settingsSchema` | object \\| null | Editable settings; `{ limit: 6 }` renders a numeric field defaulting to 6. |

Zones are not hardcoded per page — they come from a layout template:

```ts
export const LAYOUT_TEMPLATES = {
  'full-width':   { label: 'Full Width',   zones: ['top', 'main', 'bottom'] },
  'with-sidebar': { label: 'With Sidebar', zones: ['top', 'left', 'center', 'right', 'bottom'] },
  'minimal':      { label: 'Minimal',      zones: ['main'] },
}
```

The Atlas's design-system page calls the widget grid "data-driven" and that is literal: a page is a `WidgetPage` row (slug + template) plus `PageWidget` rows (widget key + zone + span + settings JSON). No code changes are needed to recompose a homepage.

## 4.5 White-label seam map

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: synthesis of the three layers above; see `07-white-label-and-ship.md` for the task list.*

| You want to change… | Touch | Rebuild | Downtime |
|---|---|---|---|
| Colours, radius, dark palette | `src/themes/<brand>/theme.css` | Yes | None (build-time) |
| A one-off spacing or font tweak | `src/app/custom.css` | No | None |
| Header / footer / homepage structure | `src/layouts/<brand>/*.tsx` | Yes | None |
| Navigation items and order | Admin → Menus (`Menu` rows) | No | None |
| Homepage composition | Admin → Pages (`WidgetPage` + `PageWidget`) | No | None |
| Site name, description, SEO tokens | Admin → Settings (`Setting` rows) | No | None |
| A whole new page type | A plugin folder (`src/plugins/<slug>/routes/`) | Yes | None |
| Logo and favicon | `users.image` + `public/uploads` + `src/app/favicon.ico` | Favicon yes | None |

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-05-agnostic-refactor-md"></a>

<!-- ===== file: 05-agnostic-refactor.md ===== -->

# 05 · The Agnostic Refactor

Twelve couplings that make NexiBase a Korean Next.js app, and the neutral seam each one should sit behind.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **RECOVERED** — the section lede below is the Atlas page lede, recovered from `src/pages/Refactor.tsx` in the site bundle.*

NexiBase is excellent at what it does, but it is deeply specific: MySQL-only type hints, Korean-first defaults baked into the core, a build-time compiler that executes plugin source with `new Function`, a middleware that makes an HTTP call to itself per plugin per request, and a plugin SDK that does not exist as a package. None of these are fatal — all of them are the places where a white-label fork will hurt you at 3am. Below: each coupling, why it bites, and the vendor-neutral replacement.

## 5.1 The twelve findings

> *Provenance: **RECOVERED** — collection `findings`, records F01–F12, with the Atlas's severity, impact statement and code evidence.*

| ID | Finding | Severity | Theme |
|---|---|---|---|
| **F01** | Plugin metadata is regex-parsed, not type-checked | `medium` | `#build`, `#tooling` |
| **F02** | Plugin source is executed with new Function() during the build | `high` | `#build`, `#security`, `#supply-chain` |
| **F03** | The data layer is MySQL-specific in the type annotations | `high` | `#data`, `#portability` |
| **F04** | Social providers allow dangerous email account linking | `high` | `#security`, `#auth` |
| **F05** | Korean-first defaults are baked into the core, not the locale layer | `high` | `#i18n`, `#localisation` |
| **F06** | The middleware calls back into the app over HTTP on the hot path | `high` | `#performance`, `#middleware` |
| **F07** | Media storage is hardwired to the local filesystem | `high` | `#ops`, `#storage` |
| **F08** | Plugin runtime state is stored as key/value rows in a generic table | `medium` | `#ops`, `#data` |
| **F09** | There is no stable plugin API — only a convention and a copy of the core | `high` | `#ecosystem`, `#api` |
| **F10** | Generated artifacts are written back into the source tree | `low` | `#build`, `#tooling` |
| **F11** | One flat model namespace and one shared migration history | `medium` | `#data`, `#ecosystem` |
| **F12** | Single-maintainer bus factor with no end-to-end safety net | `medium` | `#community`, `#testing` |

### 1. Plugin metadata is regex-parsed, not type-checked

*F01*

The scanner reads plugin.ts as text and matches fields with regular expressions rather than importing the module. Any change to formatting, quoting style or property order in a plugin's metadata file can cause a silent mis-parse: the plugin appears with a blank name, an empty slug or a missing description, and the build still succeeds.

**Severity:** medium

**Impact** — A reformat by any contributor can silently break plugin registration. The build still succeeds, so the failure surfaces at runtime as a missing menu or a 404.

```js
const getName = (key) => content.match(new RegExp(`${key}:\s*['"`]([^'"`]+)['"`]`))
```

Tags: `#build`, `#tooling`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #117 (ordinal 1), created 2026-11-09.*

---

### 2. Plugin source is executed with new Function() during the build

*F02*

Admin menu arrays and withdrawal policy arrays are executed at build time with new Function('return ' + arrayStr). That is arbitrary code execution over plugin source during your build. It also means the policy file can import nothing, use no TypeScript types, and must be a literal array — so it cannot be generated from a database or validated by a type system.

**Severity:** high

**Impact** — Any plugin you accept executes its source during your build. A malicious or compromised plugin repository can run arbitrary code with access to your CI environment, including database credentials.

```js
const arrayStr = amContent.slice(m.index + m[0].length).trim(); adminMenus = (new Function('return ' + arrayStr))()
```

Tags: `#build`, `#security`, `#supply-chain`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #118 (ordinal 2), created 2026-11-09.*

---

### 3. The data layer is MySQL-specific in the type annotations

*F03*

The schema is annotated for MySQL specifically: @db.VarChar, @db.LongText, @db.Text, and a @@fulltext index over Post.title and Post.content. Moving to Postgres means removing the annotations and replacing full-text search with tsvector — neither is a one-line change, and full-text is not optional for a community site.

**Severity:** high

**Impact** — Porting to Postgres or a serverless Postgres provider requires removing every @db annotation and rewriting the 17KB search route around tsvector. It is a project, not a migration.

```js
@db.VarChar(255) / @db.LongText / @@fulltext([title, content]) throughout schema.base.prisma
```

Tags: `#data`, `#portability`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #119 (ordinal 3), created 2026-11-09.*

---

### 4. Social providers allow dangerous email account linking

*F04*

All three social providers are configured with allowDangerousEmailAccountLinking: true. This links a social account to an existing local account purely by email match, with no proof that the provider verified that email. If a provider account is created with someone else's email address, an attacker inherits that account — including its posts, orders and admin role if applicable.

**Severity:** high

**Impact** — A social account created with a victim's email address silently inherits that account's identity, posts, orders and role. Require a provider-verified email before linking, or drop the flag.

```js
allowDangerousEmailAccountLinking: true on GoogleProvider, NaverProvider and KakaoProvider
```

Tags: `#security`, `#auth`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #120 (ordinal 4), created 2026-11-09.*

---

### 5. Korean-first defaults are baked into the core, not the locale layer

*F05*

The default site locale is 'ko', the default anonymised nickname is 탈퇴한회원_, the withdrawal reason codes are a Korean-market vocabulary, the email templates are hardcoded Korean HTML, and Google, Naver and Kakao providers are baked in. None of this is behind a configuration switch, so serving a non-Korean audience means editing core source rather than changing settings.

**Severity:** high

**Impact** — Localisation becomes a fork of core source rather than a configuration change. Every upstream merge that touches these files produces a conflict in your fork.

```js
site_locale default 'ko'; anonymised nickname template 탈퇴한회원_<token>; Naver + Kakao providers hardcoded; src/lib/email.ts ~18KB of Korean HTML
```

Tags: `#i18n`, `#localisation`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #121 (ordinal 5), created 2026-11-09.*

---

### 6. The middleware calls back into the app over HTTP on the hot path

*F06*

For every request, the proxy loops over every plugin slug and, for a matching path, performs an internal HTTP fetch to /api/settings/plugin-status?folder=... That is a network round-trip to itself inside the middleware, per plugin, per request. Under load it multiplies latency and consumes a serverless function invocation for every single page view.

**Severity:** high

**Impact** — Every request that touches a plugin path pays an internal HTTP round-trip. At scale this is a measurable latency tax and a doubled request count on your own infrastructure.

```js
const res = await fetch(`${baseUrl}/api/settings/plugin-status?folder=${folder}`) inside checkPluginBlocked()
```

Tags: `#performance`, `#middleware`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #122 (ordinal 6), created 2026-11-09.*

---

### 7. Media storage is hardwired to the local filesystem

*F07*

Uploads, avatars, banners and Tiptap images are written to the local filesystem under public/uploads and served as static files. There is no abstraction over the storage target, so containerised deployment needs a persistent volume, horizontal scaling needs sticky routing, and serverless deployment is simply broken.

**Severity:** high

**Impact** — Containerised deployment needs a persistent volume, horizontal scaling breaks, and serverless deployment loses uploaded files on every cold start. It also blocks object-storage CDNs.

```js
Sharp writes processed WebP images into public/uploads; attachment rows store a relative filePath
```

Tags: `#ops`, `#storage`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #123 (ordinal 7), created 2026-11-09.*

---

### 8. Plugin runtime state is stored as key/value rows in a generic table

*F08*

Plugin enablement and slug overrides live in the same generic Setting key-value table as site metadata and analytics credentials, with values stored as text. There is no way to query 'all disabled plugins' in SQL, no place to record an installed version, and no audit trail of who changed what.

**Severity:** medium

**Impact** — You cannot query plugin state in SQL, cannot record which version is installed, and cannot audit who toggled a plugin. A first-class plugin_registry table fixes all three.

```js
prisma.setting.findUnique({ where: { key: `plugin_${folderName}_enabled` } })
```

Tags: `#ops`, `#data`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #124 (ordinal 8), created 2026-11-09.*

---

### 9. There is no stable plugin API — only a convention and a copy of the core

*F09*

There is no plugin-kit package. A plugin author must import from the host's src/lib internals, compile against the host's generated Prisma client, and match the host's exact core version. The shop submodule is pinned to one upstream commit. In practice this means every plugin is a fork of the host rather than an independent artifact.

**Severity:** high

**Impact** — Third-party plugin authors fork the core rather than build against a contract. This is the single biggest obstacle to turning NexiBase into a platform rather than a product.

```js
src/plugins/shop is a git submodule pinned to commit ba99721; plugin code imports the host's @/lib internals
```

Tags: `#ecosystem`, `#api`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #125 (ordinal 9), created 2026-11-09.*

---

### 10. Generated artifacts are written back into the source tree

*F10*

scan-plugins.js writes src/plugins/_generated.ts and src/messages/*.json back into the source tree. Every build dirties tracked files, which causes CI diff noise, conflicts between branches, and the possibility of committing stale generated output that then contradicts the plugins folder.

**Severity:** low

**Impact** — Every build produces a dirty working tree, which causes CI diff noise and merge conflicts, and risks committing stale generated output that contradicts the plugins folder.

```js
fs.writeFileSync(path.join(OUT_DIR, `${locale}.json`), ...) writes into src/messages/
```

Tags: `#build`, `#tooling`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #126 (ordinal 10), created 2026-11-09.*

---

### 11. One flat model namespace and one shared migration history

*F11*

Plugin models are appended into one flat namespace with no prefixing, and there is exactly one ordered migration history for core plus every plugin. Plugin authors cannot ship a migration independently, and two plugins that pick the same model name break the build with a Prisma error rather than a clear ownership conflict.

**Severity:** medium

**Impact** — Plugin authors must coordinate model names globally and cannot ship migrations independently. A plugin registry with per-plugin schemas and a migration coordinator fixes this.

```js
pluginSchemas.push(`\n// ======= Plugin: ${p.folder} =======\n${content}`) — verbatim concatenation, no namespace
```

Tags: `#data`, `#ecosystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #127 (ordinal 11), created 2026-11-09.*

---

### 12. Single-maintainer bus factor with no end-to-end safety net

*F12*

The project has 18 stars, 6 forks and one open issue, and is driven by a single primary maintainer. The test suite is unit-level only — there is no Playwright or Cypress end-to-end suite in CI, so a subtle regression in the plugin compiler or the middleware can reach production undetected.

**Severity:** medium

**Impact** — A regression in the plugin compiler or the middleware can reach production with no signal. You inherit both a bus factor of one and a blind spot in CI.

```js
18 stars, 6 forks, 1 open issue; tests are tsx --test plus two .cjs guards — no browser-level suite
```

Tags: `#community`, `#testing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `findings`, record #128 (ordinal 12), created 2026-11-09.*

## 5.2 The thirteen recommendations

> *Provenance: **RECOVERED** — collection `recs`, records R01–R13, scored 1–5 by the Atlas for effort, impact and payoff.*

| ID | Recommendation | Fixes | Effort | Impact | Payoff | Blast radius |
|---|---|---|---|---|---|---|
| **R02** | Stop executing plugin source during the build | `F02` | 2 | 5 | **5** | `scanner + every plugin` |
| **R04** | Require verified email before linking social accounts | `F04` | 2 | 4 | **5** | `auth` |
| **R07** | Put a storage driver behind every upload | `F07` | 3 | 5 | **5** | `uploads, attachments, avatars` |
| **R05** | Abstract the compliance and locale profiles | `F05` | 4 | 4 | **5** | `withdrawal, auth, email, i18n` |
| **R12** | Build a plugin conformance kit and a browser-level test suite | `F12` | 4 | 4 | **5** | `CI, plugin authoring` |
| **R09** | Publish a real plugin SDK | `F09` | 5 | 5 | **5** | `core public surface` |
| **R01** | Replace source-text parsing with a typed manifest | `F01` | 2 | 4 | **4** | `scanner only` |
| **R06** | Resolve plugin state in-process, not over HTTP | `F06` | 2 | 4 | **4** | `middleware` |
| **R08** | Promote plugin state to a real table | `F08` | 2 | 3 | **4** | `plugins, settings, admin` |
| **R13** | Abstract authentication behind a provider interface | `F04` | 4 | 4 | **4** | `auth, all protected routes` |
| **R03** | Introduce a repository seam over Prisma | `F03` | 5 | 5 | **4** | `all feature code` |
| **R11** | Namespace plugin schemas and coordinate migrations | `F11` | 5 | 4 | **4** | `schema, migrations, all plugins` |
| **R10** | Emit generated artifacts outside the source tree | `F10` | 1 | 3 | **3** | `build only` |

### 1. Replace source-text parsing with a typed manifest

*R01*

Move plugin metadata out of 'parse the file with a regex' and into 'import a declared object and validate it'. The compiler keeps its power (it still generates everything) but loses its fragility.

**Addresses:** F01 · **Blast radius:** scanner only

**Effort / impact / payoff:** 2 / 4 / 4 (1–5)

**Current state** — scan-plugins.js reads plugin.ts as text and matches name, slug, version, author, description and defaultEnabled with per-field regular expressions.

**Proposed** — Each plugin exports a plugin.manifest.ts that is imported by the scanner and validated with a runtime schema (Zod or Valibot). Unrecognised fields are rejected at build time; a missing slug fails with a precise message naming the file and field.

**Why it works** — The scanner already runs inside Node before the build, so importing a TypeScript module is trivial — use tsx or esbuild-register to load it. Type safety plus schema validation removes an entire class of silent mis-parses and lets the compiler depend on real values rather than string slices.

**Diff size:** ~200 LOC in the scanner + 1 file per plugin

**Neutral target:** `Schema-validated manifest`

Tags: `#build`, `#tooling`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #129 (ordinal 1), created 2026-11-09.*

---

### 2. Stop executing plugin source during the build

*R02*

Replace every new Function() call with a static, validated data file. The build must never execute code from a repository you have not audited line by line.

**Addresses:** F02 · **Blast radius:** scanner + every plugin

**Effort / impact / payoff:** 2 / 5 / 5 (1–5)

**Current state** — Admin menus and withdrawal policies are sliced out of the source and evaluated with new Function('return ' + arrayStr) to obtain a real runtime value.

**Proposed** — Ship admin/menus.json and withdrawal-policy.json as plain JSON, validated with the same schema. If TypeScript ergonomics are wanted, keep .ts files but compile them with a restricted evaluator that only permits literal expressions — never arbitrary code.

**Why it works** — This removes arbitrary code execution from the build pipeline entirely. A malicious plugin can no longer exfiltrate CI secrets or run a payload during npm run build. It also makes the policy files machine-readable by other tools, which matters for compliance audits.

**Diff size:** ~150 LOC + one file per plugin

**Neutral target:** `Static JSON + schema validation`

Tags: `#build`, `#security`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #130 (ordinal 2), created 2026-11-09.*

---

### 3. Introduce a repository seam over Prisma

*R03*

Keep Prisma as the default implementation, but define the data access surface as interfaces so a second implementation can exist without touching feature code.

**Addresses:** F03 · **Blast radius:** all feature code

**Effort / impact / payoff:** 5 / 5 / 4 (1–5)

**Current state** — Feature code calls prisma.user.findUnique and similar directly, in hundreds of places. The generated client type is the API and it is MySQL-shaped.

**Proposed** — Define narrow repository interfaces (UserRepository, PostRepository, BoardRepository, NotificationRepository) with Prisma-backed implementations today. Strip the @db.* annotations into a per-dialect Prisma generator profile, and replace @@fulltext with a SearchPort that has a MySQL FULLTEXT implementation and a Postgres tsvector implementation.

**Why it works** — A repository seam is not about replacing Prisma — Prisma is excellent. It is about making the choice reversible. It also gives you a natural home for the authorisation rules that currently live scattered inside route handlers.

**Diff size:** ~800-1500 LOC across features + new interface files

**Neutral target:** `Repository interfaces over SQL`

Tags: `#data`, `#portability`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #131 (ordinal 3), created 2026-11-09.*

---

### 4. Require verified email before linking social accounts

*R04*

Close the account-linking hole by default and make the behaviour an explicit, configurable policy rather than a hardcoded flag.

**Addresses:** F04 · **Blast radius:** auth

**Effort / impact / payoff:** 2 / 4 / 5 (1–5)

**Current state** — Google, Naver and Kakao providers all set allowDangerousEmailAccountLinking: true, which links a social login to an existing local account purely by email string match.

**Proposed** — Remove the flag. When a social login returns an email that already belongs to a local account, require the user to confirm ownership of that email through the existing email-certification flow before linking. Record the decision in the Account row so it is auditable.

**Why it works** — The vulnerability only exists where a provider permits an unverified email on an account. Even with verified-email providers, an explicit confirmation step is the standard defence-in-depth pattern and costs one extra screen.

**Diff size:** ~120 LOC in auth-options.ts + one confirm page

**Neutral target:** `Explicit linking policy`

Tags: `#security`, `#auth`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #132 (ordinal 4), created 2026-11-09.*

---

### 5. Abstract the compliance and locale profiles

*R05*

Turn the Korean-shaped compliance vocabulary into a pluggable profile so the withdrawal engine, the default locale and the legal templates are configuration rather than source.

**Addresses:** F05 · **Blast radius:** withdrawal, auth, email, i18n

**Effort / impact / payoff:** 4 / 4 / 5 (1–5)

**Current state** — The withdrawal reason codes, the anonymised nickname template, the default site locale and the email templates are hardcoded in the core, and the auth providers are fixed to Google, Naver and Kakao.

**Proposed** — Introduce a ComplianceProfile interface describing the reason-code vocabulary, the anonymisation templates, the retention rules and the required legal documents. Ship a 'kr-pipa' profile and a 'gdpr' profile. Move the OAuth providers into a provider registry read from configuration, and extract the email templates into locale-keyed files with a shared layout.

**Why it works** — The withdrawal engine itself is excellent — it is the vocabulary and the defaults that are Korean-specific. A profile interface means a new jurisdiction is a new file plus a setting, not a fork.

**Diff size:** ~600 LOC + new profile files

**Neutral target:** `ComplianceProfile + LocaleProfile`

Tags: `#i18n`, `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #133 (ordinal 5), created 2026-11-09.*

---

### 6. Resolve plugin state in-process, not over HTTP

*R06*

Replace the middleware's internal HTTP fetch with an in-process lookup so the hot path stops paying a network round-trip per plugin.

**Addresses:** F06 · **Blast radius:** middleware

**Effort / impact / payoff:** 2 / 4 / 4 (1–5)

**Current state** — checkPluginBlocked() loops over every plugin slug and, for matching paths, fetches /api/settings/plugin-status from the application's own origin.

**Proposed** — Compute the set of disabled plugin slugs once at boot and hold it in a module-level map, refreshed when the admin toggles a plugin. Or, if the middleware must stay edge-compatible, read from a KV store that the admin write path updates. Either way the read is O(1) and involves no HTTP.

**Why it works** — This also removes the Prisma import from the middleware, which is what forces the Node runtime today. With a KV-backed lookup the middleware becomes edge-deployable, which is a meaningful hosting unlock.

**Diff size:** ~120 LOC in proxy.ts + admin toggle hook

**Neutral target:** `In-process registry`

Tags: `#performance`, `#middleware`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #134 (ordinal 6), created 2026-11-09.*

---

### 7. Put a storage driver behind every upload

*R07*

Separate 'where bytes live' from 'what the app does with them' so uploads work on any hosting target and can be served from a CDN.

**Addresses:** F07 · **Blast radius:** uploads, attachments, avatars

**Effort / impact / payoff:** 3 / 5 / 5 (1–5)

**Current state** — Sharp processes images and writes them to the local filesystem under public/uploads; the PostAttachment row stores a relative filePath.

**Proposed** — Define a StorageDriver interface with put, read, delete, url and exists. Ship LocalDiskDriver (current behaviour), S3Driver and a Supabase Storage driver. Sharp processing moves into the driver or into a shared processing step before the write, and the attachment row stores an object key plus a driver hint rather than a path.

**Why it works** — This is the change that unlocks serverless deployment, horizontal scaling and CDN delivery. It is also the change most often needed by an agency white-label, because clients want their media in their own bucket.

**Diff size:** ~400 LOC across upload, tiptap and profile-image routes

**Neutral target:** `StorageDriver interface`

Tags: `#ops`, `#storage`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #135 (ordinal 7), created 2026-11-09.*

---

### 8. Promote plugin state to a real table

*R08*

Move plugin enablement, slug and configuration out of the generic key/value table into a first-class registry with proper typing and an audit trail.

**Addresses:** F08 · **Blast radius:** plugins, settings, admin

**Effort / impact / payoff:** 2 / 3 / 4 (1–5)

**Current state** — Plugin state is stored as Setting rows: plugin_<folder>_enabled and plugin_<folder>_slug, values as text, alongside site metadata and analytics credentials.

**Proposed** — Create a plugin_registry table with folder, slug, enabled, installed_version, config (jsonb), installed_at and updated_by. The admin UI writes structured rows, the middleware reads a single indexed query, and a change log records every toggle.

**Why it works** — Beyond tidiness, this makes plugin state queryable, versionable and auditable — which you need the moment you support more than one deployment or want to know what is installed on a given environment.

**Diff size:** ~250 LOC + one migration

**Neutral target:** `plugin_registry table`

Tags: `#ops`, `#data`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #136 (ordinal 8), created 2026-11-09.*

---

### 9. Publish a real plugin SDK

*R09*

Turn the implicit contract into a versioned package so third parties can build against NexiBase without forking it.

**Addresses:** F09 · **Blast radius:** core public surface

**Effort / impact / payoff:** 5 / 5 / 5 (1–5)

**Current state** — Plugins import the host's @/lib internals and compile against the host's generated Prisma client. The shop plugin is a submodule pinned to one core commit.

**Proposed** — Publish a @nexibase/plugin-kit package exporting the PluginContext type (session, prisma, settings, notifications, slug), the plugin manifest schema, the withdrawal policy types and a createPlugin() helper. Core exposes a stable adapter surface; internals stay private. Plugins then declare a peer range.

**Why it works** — This is the difference between a CMS that one team can extend and a platform that many teams can extend. Without it, every plugin is a fork, and upstream merges become impossible.

**Diff size:** ~1200 LOC + packaging + CI

**Neutral target:** `Versioned plugin-kit package`

Tags: `#ecosystem`, `#api`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #137 (ordinal 9), created 2026-11-09.*

---

### 10. Emit generated artifacts outside the source tree

*R10*

Stop writing generated files into tracked directories so builds stop dirtying the working tree.

**Addresses:** F10 · **Blast radius:** build only

**Effort / impact / payoff:** 1 / 3 / 3 (1–5)

**Current state** — scan-plugins.js writes src/plugins/_generated.ts and src/messages/*.json; scan-layouts.js writes src/layouts/_generated.ts and _component-map.ts.

**Proposed** — Write every generated artifact into .generated/ (gitignored) and point the tsconfig path alias and the next-intl message loader at it. Add the directory to .gitignore and to the build container's cache layer.

**Why it works** — This is a small change with disproportionate benefit: no more CI diff noise, no more merge conflicts on generated files, no risk of committing stale output that contradicts the plugins folder.

**Diff size:** ~40 LOC + tsconfig + gitignore

**Neutral target:** `Gitignored build directory`

Tags: `#build`, `#tooling`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #138 (ordinal 10), created 2026-11-09.*

---

### 11. Namespace plugin schemas and coordinate migrations

*R11*

Give each plugin its own model namespace and its own migration history so plugins can evolve independently.

**Addresses:** F11 · **Blast radius:** schema, migrations, all plugins

**Effort / impact / payoff:** 5 / 4 / 4 (1–5)

**Current state** — Plugin models are appended verbatim into one flat schema; model names must be globally unique; there is one shared migration history for core plus every plugin.

**Proposed** — Prefix plugin models with the plugin namespace (polls.Poll) or map them to prefixed tables (polls_poll), keep a separate migration directory per plugin, and add a coordinator that produces a deterministic merged migration plan.

**Why it works** — This is what makes the plugin model scalable past a handful of plugins. It is also the prerequisite for the remote plugin registry in R09 — a registry cannot accept third-party models without a namespace rule.

**Diff size:** ~600 LOC + migration tooling

**Neutral target:** `Per-plugin schema + migration coordinator`

Tags: `#data`, `#ecosystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #139 (ordinal 11), created 2026-11-09.*

---

### 12. Build a plugin conformance kit and a browser-level test suite

*R12*

Turn the plugin contract from a convention into something that can be verified automatically, and cover the core flows end to end.

**Addresses:** F12 · **Blast radius:** CI, plugin authoring

**Effort / impact / payoff:** 4 / 4 / 5 (1–5)

**Current state** — Tests are colocated unit tests plus two .cjs guards. There is no browser-level suite and no way to assert that a plugin honours the contract.

**Proposed** — Create a plugin-kit test harness that spins up a fixture plugin and asserts the contract: manifest shape, schema validity, route wrapper generation, withdrawal policy completeness, locale key coverage. Add a Playwright suite covering install, sign-in, create a post, comment, withdraw, and the admin widget drag-and-drop.

**Why it works** — The whole architecture rests on convention. Convention without a conformance kit is documentation that drifts. This also de-risks the upstream merge cadence: a failing contract test tells you immediately whether an upstream change broke your plugin.

**Diff size:** ~900 LOC + CI wiring

**Neutral target:** `Contract tests + e2e suite`

Tags: `#community`, `#testing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #140 (ordinal 12), created 2026-11-09.*

---

### 13. Abstract authentication behind a provider interface

*R13*

Move next-auth v4 behind an AuthProvider interface so the auth implementation is a swappable choice rather than a dependency of every feature.

**Addresses:** F04 · **Blast radius:** auth, all protected routes

**Effort / impact / payoff:** 4 / 4 / 4 (1–5)

**Current state** — next-auth v4 with a JWT session strategy, a Prisma adapter, three social providers and a credentials provider whose authorize() contains the entire login policy. Every protected route calls getServerSession(authOptions).

**Proposed** — Define an AuthProvider interface with getSession, signIn, signOut and requireRole. Ship a NextAuthAdapter today and an AuthJsV5Adapter alongside it. Move the OAuth provider list and the login policy (email login enabled, signup enabled, captcha provider) into a configuration-driven auth policy.

**Why it works** — NextAuth v4 is in maintenance and its migration path is well documented, but the real problem is not the version — it is that the policy is embedded in the provider definition. Separating policy from mechanism lets you change captcha vendors, add SAML, or move to Auth.js v5 without touching a single feature file.

**Diff size:** ~500 LOC + one adapter per implementation

**Neutral target:** `AuthProvider interface`

Tags: `#security`, `#auth`

> *Provenance: **RECOVERED** — Atlas research DB, collection `recs`, record #141 (ordinal 13), created 2026-11-09.*

## 5.3 A sequencing plan

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: derived from the Atlas `recs` scores and the `finding` → `blastRadius` fields; the grouping and ordering are this bundle's own.*

The Atlas presents R01–R13 as a flat list. They are not independent: R09 (plugin SDK) is a precondition for R12 (conformance kit), R03 (repository seam) makes R11 (namespaced schemas) tractable, and R02 (stop executing plugin source) should land before anyone writes a third-party plugin against R09. Ordered by dependency rather than by score, they fall into four waves.

### **Wave 1 — stop the bleeding** (low effort, high payoff, no schema change)

In scope: `R02`, `R01`, `R06`, `R10`.

Four changes that remove the two security findings, the hot-path HTTP call and the dirty working tree. None of them touches the database, so they can ship in a single release and be reverted independently.

### **Wave 2 — introduce the seams** (medium effort, no behaviour change)

In scope: `R03`, `R09`, `R07`, `R13`.

Repository, plugin SDK, storage driver and auth provider interfaces. These are pure refactorings: the MySQL implementation stays, but every call site now goes through an interface you can swap.

### **Wave 3 — neutralise the defaults** (medium effort, visible product change)

In scope: `R05`, `R08`, `R04`.

Compliance and locale profiles, a real plugin-state table, and verified-email linking. This wave changes admin UI and onboarding, so it needs a release note and a migration.

### **Wave 4 — structural** (high effort, only with a conformance kit in place)

In scope: `R11`, `R12`.

Namespaced plugin schemas and coordinated migrations are only safe once R12's conformance kit can prove plugins still work. Do these last, or not at all if you do not intend third-party plugins.

### Why this order and not the Atlas's score order

R01 has the highest payoff in the Atlas's scoring, and it is genuinely the highest-leverage single change. But R02 is a *security* fix with a smaller diff, and R06 removes a latency multiplier that affects every request in production. In a fork that is already deployed, the ordering is:

- **Security before architecture.** R02 and R04 close account-linking and build-time code execution. Nothing else matters if a malicious plugin repository can read your CI secrets.
- **Latency before purity.** R06 turns up to five internal HTTP round trips per request into an in-process map lookup. Users feel this; they do not feel a repository interface.
- **Seams before structural change.** R03, R07, R09 and R13 do not change behaviour. They are the safest possible way to prepare for the changes that do.
- **Structural change last, and only with tests.** R11 and R12 rewrite the schema contract. Without a conformance kit, a mistake here is discovered by your users.

### The five recommendations a *non*-Korean fork can skip

Not every fork needs all thirteen. If the deployment will never serve Korean users and will never accept third-party plugins, the minimum viable set is R01, R02, R06, R10 and R07 — parse the manifest safely, stop executing plugin source, remove the self-HTTP call, keep the tree clean, and put storage behind a driver. R05 (compliance profiles) and R08 (plugin state table) become urgent only when the fork must satisfy a different jurisdiction or must support disable/enable at scale.

## 5.4 What is already vendor-neutral

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: repository inspection at `nexibase/nexibase@f130490`.*

A refactor plan that touches everything is a rewrite. These parts of NexiBase are already portable and should be left alone:

| Subsystem | Why it is already neutral |
|---|---|
| Theme layer | Pure CSS custom properties in `theme.css`; the scanner copies a file and writes a manifest. No MySQL, no Korean text, no Next-specific API beyond CSS. |
| Layout layer | Three React components behind a dynamic-import map. Portable to any React framework. |
| Widget metadata contract | A plain object with six documented fields. Framework-agnostic in shape; only the renderer is Next-specific. |
| Board / post / comment domain logic | Plain Prisma queries over well-normalised models. The models are portable; only the `@db.*` type hints and `@@fulltext` are dialect-specific. |
| Install wizard flow | Install state is derived from two database facts (`site_initialized` and user count) and cached in-process. The *mechanism* is neutral; only the seeded content is Korean. |

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-06-clone-modify-extend-md"></a>

<!-- ===== file: 06-clone-modify-extend.md ===== -->

# 06 · Clone, Modify, Extend

From a clean machine to a working local install, then to your first change — with the runbook the Atlas publishes and the commands this bundle verified.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

## 6.1 Prerequisites

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `Dockerfile` (`node:20-slim`), `docker-compose.yml` (`mysql:8.0`), `package.json` scripts and `.env.example` at `nexibase/nexibase@f130490`.*

| Requirement | Version | Evidence |
|---|---|---|
| Node.js | 20.x | `Dockerfile` builds and runs on `node:20-slim`; no `engines` field is declared in `package.json` |
| MySQL | 8.0+ | `docker-compose.yml` pins `mysql:8.0`; the schema uses `@db.*` MySQL type hints and `@@fulltext` |
| Package manager | npm | `package-lock.json` is committed; `pnpm`/`yarn` are not wired into the scripts |
| git | 2.x with submodule support | `src/plugins/shop` is a submodule declared in `.gitmodules` |
| Optional | Docker + Compose | The lowest-friction path: MySQL, Sharp and the uploads volume all work unmodified |

## 6.2 The runbook, phase by phase

> *Provenance: **RECOVERED** — collection `runbook`, 21 steps across 8 phases, with the Atlas's own notes and commands.*

| Phase | Steps | What it achieves |
|---|---|---|
| Phase 1 | 1 | Clone with submodules and rename the remote |
| Phase 2 | 2 | Create the database · Write the environment file |
| Phase 3 | 1 | Install dependencies and run migrations |
| Phase 4 | 1 | Run the install wizard |
| Phase 5 | 6 | Rebrand: locale and seed copy first · Rebrand: theme · Rebrand: layout override · Rebrand: remove the upstream demo widgets · Rebrand: decide the plugin set · Rebrand: product metadata and assets |
| Phase 6 | 3 | Compliance: write the policies · Compliance: audit the withdrawal policies · Compliance: schedule the withdrawal cron |
| Phase 7 | 5 | Ship: build and run · Ship: Docker · Ship: reverse proxy and TLS · Ship: backups · Ship: remove the operator tooling |
| Phase 8 | 2 | Upstream hygiene · Track the upstream changelog |

### Phase 1

#### 1. Clone with submodules and rename the remote

Clone the repository with its submodules so the shop plugin is present, then rename the origin remote to upstream and add your own repository as origin. This preserves the ability to pull upstream fixes later.

**Note** — MIT licence: keep the LICENSE file and the copyright notice in any distribution.

```bash
git clone --recurse-submodules https://github.com/nexibase/nexibase.git nexibase
cd nexibase
git remote rename origin upstream
git remote add origin git@github.com:<you>/nexibase.git
git checkout -b brand/v1
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #163 (ordinal 1), created 2026-11-09.*

---

### Phase 2

#### 2. Create the database

Create an empty utf8mb4 database and a user that can create tables. The collation should be utf8mb4_unicode_ci to match the schema's expectations for emoji and CJK content.

**Note** — Keep the root/admin account separate from the application account so a compromised app cannot drop the schema.

```bash
CREATE DATABASE nexibase CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nexibase'@'%' IDENTIFIED BY '<strong-password>';
GRANT ALL PRIVILEGES ON nexibase.* TO 'nexibase'@'%';
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #164 (ordinal 2), created 2026-11-09.*

---

#### 3. Write the environment file

Copy the example environment file and fill in the database connection, the NextAuth secret and the canonical URLs. The secret must be a long random value — rotate it per environment.

**Note** — Required: MYSQL_HOST, MYSQL_PORT, MYSQL_USER, MYSQL_PASS, MYSQL_DB, DATABASE_URL, NEXTAUTH_SECRET, NEXTAUTH_URL, NEXT_PUBLIC_APP_URL.

```bash
cp .env.example .env
openssl rand -base64 32
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #165 (ordinal 3), created 2026-11-09.*

---

### Phase 3

#### 4. Install dependencies and run migrations

The postinstall hook runs the three scanners and prisma generate. Then apply the migration history. The scanners must have run before the build, which is why they are wired into every npm script.

**Note** — db:setup = prisma migrate deploy && prisma generate. Do not edit prisma/schema.prisma — it is regenerated on every build.

```bash
npm install
npm run db:setup
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #166 (ordinal 4), created 2026-11-09.*

---

### Phase 4

#### 5. Run the install wizard

Start the dev server and open /install. Choose a language, create the administrator account and enter the site name. The wizard seeds the default boards, menus and widgets for that locale.

**Note** — The proxy redirects every other route to /install until the site_initialized setting is set and at least one user exists.

```bash
npm run dev
# open http://localhost:3000/install
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #167 (ordinal 5), created 2026-11-09.*

---

### Phase 5

#### 6. Rebrand: locale and seed copy first

Do the copy work before the visual work. Copy en.json to your locale and translate the values while keeping the key structure; then copy seed-en.ts to seed-<locale>.ts and translate the display name and strings.

**Note** — Both files are required for a locale to be offered at /install. The scanner intersects them.

```bash
cp src/locales/en.json src/locales/<locale>.json
cp src/lib/install/seed-en.ts src/lib/install/seed-<locale>.ts
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #168 (ordinal 6), created 2026-11-09.*

---

#### 7. Rebrand: theme

Create a theme folder with a theme.css of CSS custom properties. The scanner copies it to public/themes and adds it to the theme manifest, which is what the admin picker reads.

**Note** — No application code changes are required. Select the theme in Admin → Settings.

```bash
mkdir -p src/themes/<brand>
cp src/themes/default/theme.css src/themes/<brand>/theme.css
# edit the CSS custom properties, then re-run the scanner
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #169 (ordinal 7), created 2026-11-09.*

---

#### 8. Rebrand: layout override

Create a layout folder. Provide only the components you want to change — missing ones fall back to the default layout, so overriding just the Header is a valid and common pattern.

**Note** — The default layout folder must always contain Header, HomePage and Footer or the scanner fails the build.

```bash
mkdir -p src/layouts/<brand>
cp src/layouts/default/Header.tsx src/layouts/<brand>/Header.tsx
cp src/layouts/default/Footer.tsx src/layouts/<brand>/Footer.tsx
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #170 (ordinal 8), created 2026-11-09.*

---

#### 9. Rebrand: remove the upstream demo widgets

Delete the NexiBase-specific widgets. They live in src/widgets/ rather than in a plugin, so they are always available and cannot be disabled — they have to be removed.

**Note** — Also remove their entries from the seeded widget pages, or the grid will reference missing keys.

```bash
rm src/widgets/NexibaseHero.tsx src/widgets/NexibaseHero.meta.ts
rm src/widgets/NexibaseHomeHero.tsx src/widgets/NexibaseHomeHero.meta.ts
rm src/widgets/NexibaseLandingHero.tsx src/widgets/NexibaseLandingHero.meta.ts
rm src/widgets/PgPromoSir.tsx src/widgets/PgPromoSir.meta.ts
rm src/widgets/DemoGuide.tsx src/widgets/DemoGuide.meta.ts
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #171 (ordinal 9), created 2026-11-09.*

---

#### 10. Rebrand: decide the plugin set

The polls and vibe-coding-recipes plugins depend on the Anthropic SDK. If you do not want that dependency, delete the plugin folders and their seed rows, and drop @anthropic-ai/sdk from the dependencies.

**Note** — Every remaining plugin must still ship a withdrawal-policy.ts, even an empty array — the build fails without it.

```bash
rm -rf src/plugins/vibe-coding-recipes
rm -rf src/plugins/polls
npm uninstall @anthropic-ai/sdk
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #172 (ordinal 10), created 2026-11-09.*

---

#### 11. Rebrand: product metadata and assets

Change the package name and version, replace the favicon and logo assets, and update the application version injected by next.config.ts.

**Note** — NEXT_PUBLIC_APP_VERSION is injected from package.json at build time and surfaced by the admin version endpoint.

```bash
# package.json: name + version
# replace src/app/favicon.ico
# replace public/ logo assets
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #173 (ordinal 11), created 2026-11-09.*

---

### Phase 6

#### 12. Compliance: write the policies

Publish the terms of service, privacy policy and any cookie notice as versioned Policy rows. Publish a new version rather than editing a live document.

**Note** — The upstream AGENTS.md states the cookie-consent feature was removed on purpose and must not be reintroduced without an explicit request.

```bash
# Admin → Policies → create slug + version + content, activate one version
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #174 (ordinal 12), created 2026-11-09.*

---

#### 13. Compliance: audit the withdrawal policies

Review src/lib/core-withdrawal-policy.ts and every plugin's withdrawal-policy.ts. Confirm that no model holding personal data is marked 'retain' by accident — a withdrawal that keeps an email address is a privacy incident.

**Note** — Core models holding personal data include UserAddress, LoginAttempt and the two FAQ ledgers.

```bash
cat src/lib/core-withdrawal-policy.ts
cat src/plugins/*/withdrawal-policy.ts
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #175 (ordinal 13), created 2026-11-09.*

---

#### 14. Compliance: schedule the withdrawal cron

Phase 2 of the withdrawal pipeline only runs when the cron script is executed. If no scheduler calls it, personal data is anonymised but never deleted — the job rows stay in 'pending' forever.

**Note** — Schedule these with cron, systemd timers or your platform's scheduler. Verify the job status reaches 'done'.

```bash
npm run cron:withdrawal-retry
npm run cron:withdrawal-verify
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #176 (ordinal 14), created 2026-11-09.*

---

### Phase 7

#### 15. Ship: build and run

Build the production bundle and start it. The build runs the scanners, the cookie-consent guard, prisma generate and next build in sequence.

**Note** — Set NODE_ENV=production. The build writes into src/, so the working tree will be dirty — commit or gitignore the generated files.

```bash
npm run build
npm start
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #177 (ordinal 15), created 2026-11-09.*

---

#### 16. Ship: Docker

The repository ships a Dockerfile and docker-compose.yml. Docker is the lowest-friction option because MySQL, Sharp and the local uploads volume all work without modification.

**Note** — Mount a named volume for /app/public/uploads so media survives container replacement.

```bash
docker compose up -d --build
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #178 (ordinal 16), created 2026-11-09.*

---

#### 17. Ship: reverse proxy and TLS

Terminate TLS in front of the Node process and forward the original host and protocol, because NextAuth and the site URL settings depend on the forwarded headers.

**Note** — Set NEXTAUTH_URL and NEXT_PUBLIC_APP_URL to the public https URL — they must match exactly.

```bash
# nginx
proxy_set_header Host $host;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #179 (ordinal 17), created 2026-11-09.*

---

#### 18. Ship: backups

Back up the MySQL database and the uploads directory on the same schedule. Restoring the database without the media directory leaves broken attachments; the reverse leaves orphan files.

**Note** — Restore into a staging environment and verify before trusting a backup.

```bash
mysqldump --single-transaction --routines nexibase | gzip > nexibase-$(date +%F).sql.gz
tar czf uploads-$(date +%F).tar.gz public/uploads
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #180 (ordinal 18), created 2026-11-09.*

---

#### 19. Ship: remove the operator tooling

Delete the deploy/home/ directory. It contains a deployment and audit harness for the maintainer's own production site and its own README states it must not be run for ordinary deployments.

**Note** — Leaving it in place risks an operator running it against the wrong host.

```bash
rm -rf deploy/home
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #181 (ordinal 19), created 2026-11-09.*

---

### Phase 8

#### 20. Upstream hygiene

Keep the upstream remote configured and periodically merge or cherry-pick upstream releases into your brand branch. Upstream ships roughly a release every week, so do this monthly rather than at the end of a quarter.

**Note** — Expect conflicts in the scanner and the auth options — those are the two files upstream changes most often.

```bash
git remote -v
git fetch upstream --tags
git log --oneline upstream/main..brand/v1
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #182 (ordinal 20), created 2026-11-09.*

---

#### 21. Track the upstream changelog

Upstream keeps release notes in docs/releases/. Read them before merging — several releases are behaviour changes disguised as version bumps, for example the social-only registration change in v0.35.0.

**Note** — Notable upstream changes: cookie consent removed (v0.34.0), social-only registration (v0.35.0), MySQL install guidance (v0.35.1), Next.js 16.4.3 (v0.35.2).

```bash
git fetch upstream --tags
git show upstream/v0.35.2 --stat
```

> *Provenance: **RECOVERED** — Atlas research DB, collection `runbook`, record #183 (ordinal 21), created 2026-11-09.*

---

## 6.3 The local development loop

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `package.json` scripts and `.gitignore` at `nexibase/nexibase@f130490`.*

`npm run dev` is not just `next dev`. It is a five-stage pipeline, and knowing the order explains most "why is my change not showing up" moments:

```text
node scripts/scan-plugins.js     # 1. plugins  -> manifest, schema, routes, widgets, locales
node scripts/scan-layouts.js    # 2. layouts  -> component map
node scripts/scan-themes.js     # 3. themes   -> public/themes/*.css + manifest
prisma generate                 # 4. client   -> typed Prisma client from the merged schema
next dev --turbopack            # 5. app      # dev server on :3000
```

A first run looks like this:

```bash
git clone --recurse-submodules https://github.com/nexibase/nexibase.git nexibase
cd nexibase
cp .env.example .env          # fill in MYSQL_*, DATABASE_URL, NEXTAUTH_*, NEXT_PUBLIC_APP_URL
npm install                   # postinstall runs the three scanners + prisma generate
npm run db:setup              # prisma migrate deploy && prisma generate
npm run dev                   # http://localhost:3000 -> redirects to /install
```

Two behaviours surprise people on the first run:

- **The install wizard gates everything.** Until `site_initialized` is `'true'` *and* at least one user exists, the proxy redirects every route except `/install`, `/api/install`, `/api/auth` and `/_next/` to the wizard. There is no way to bypass it with a direct URL.
- **`npm install` dirties the tree.** `postinstall` runs the scanners, so a fresh clone immediately shows modified/untracked generated files. They are gitignored, which is why `git status` stays clean — but they are on disk and they are what the compiler reads.

## 6.4 Modify: a change-impact map

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: derived from the repository layout and the scanner output paths; the rebuild column reflects which files the three scanners regenerate.*

Before editing anything, find the row that matches the change you want. The "rebuild" column is the one people get wrong.

| You want to… | Edit | Rebuild? | Notes |
|---|---|---|---|
| Change a core model | `prisma/schema.base.prisma` | Yes + migration | Keep the `@@index([email])` anchor in `User` — plugin relations inject before it |
| Change a plugin model | `src/plugins/<slug>/schema.prisma` | Yes + migration | Prefix new model names to avoid collisions (risk #12) |
| Change page copy | `src/locales/<locale>.json` | Yes | Merged into `src/messages/<locale>.json` by the scanner |
| Change a menu label | Admin → Menus | No | Menus are `Menu` rows, not code |
| Change the homepage | Admin → Pages | No | `WidgetPage` + `PageWidget` rows |
| Change colours | `src/themes/<brand>/theme.css` | Yes | Scanner copies to `public/themes/` and regenerates the manifest |
| Tweak spacing on one page | `src/app/custom.css` | No | Loaded after the theme sheet; `src/app/custom.example.css` is the template |
| Change header/footer | `src/layouts/<brand>/Header.tsx` | Yes | Missing components fall back to `default` |
| Add a route | `src/app/[locale]/<path>/page.tsx` | No | Hand-written routes are not scanner-managed |
| Add a plugin route | `src/plugins/<slug>/routes/page.tsx` | Yes | Copied to `src/app/[locale]/<slug>/` |
| Change auth providers | `src/lib/auth-options.ts` | Yes | Providers are imported at module scope |
| Change withdrawal rules | `src/lib/core-withdrawal-policy.ts` + `src/plugins/*/withdrawal-policy.ts` | Yes | The scanner evaluates these files; they must stay array literals |
| Bump the displayed version | `package.json` → `version` | Yes | `NEXT_PUBLIC_APP_VERSION` is injected at build time |

## 6.5 Extend: four recipes

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: grounded in the `polls` plugin, `src/widgets/`, `src/themes/` and `src/locales/` at `f130490`.*

### Recipe 1 — a new plugin

The full walkthrough is in `02-plugin-system.md` §2.4. The short form: create `src/plugins/<slug>/`, add `plugin.ts` and `withdrawal-policy.ts` (both required), then add only the capability folders you need. The scanner does the rest.

```text
src/plugins/<slug>/
├── plugin.ts               # required — identity + defaultEnabled
├── withdrawal-policy.ts    # required — may be an empty array
├── schema.prisma           # optional — plugin models
├── schema.user.prisma      # optional — relation lines for User
├── routes/page.tsx         # optional — public page
├── api/route.ts            # optional — API handlers
├── admin/page.tsx          # optional — admin screen
├── admin/menus.ts          # optional — admin sidebar entry
├── menus/header.ts         # optional — header menu entry
├── widgets/<Name>.tsx      # optional — widget component
└── widgets/<Name>.meta.ts  # optional — widget metadata
```

### Recipe 2 — a new widget

A widget is two files: a component and a metadata object. Put it in `src/widgets/` for a core widget (always available) or in `src/plugins/<slug>/widgets/` for a plugin widget (available while enabled).

```tsx
// src/widgets/TeamDirectory.tsx
export default function TeamDirectory({ settings }: { settings?: { limit?: number } }) {
  const limit = settings?.limit ?? 6
  return <div className="grid grid-cols-2 gap-3 md:grid-cols-3">{/* ... */}</div>
}

// src/widgets/TeamDirectory.meta.ts
export default {
  ssr: true,
  title: 'Team Directory',
  defaultZone: 'center',
  defaultColSpan: 4,
  defaultRowSpan: 2,
  settingsSchema: { limit: 6 },
}
```

### Recipe 3 — a new theme

```bash
mkdir -p src/themes/acme
cp src/themes/default/theme.css src/themes/acme/theme.css
cp src/themes/default/theme.meta.ts src/themes/acme/theme.meta.ts
# edit the custom properties, then:
npm run dev        # scan-themes copies to public/themes/acme.css
```

The token list is in `04-design-system.md` §4.2. Both `:root` and `.dark` blocks are required.

### Recipe 4 — a new locale

Two files are mandatory; the scanner intersects them and only offers the language at `/install` when both exist.

```bash
cp src/locales/en.json src/locales/ja.json
cp src/lib/install/seed-en.ts src/lib/install/seed-ja.ts
# translate the values, keep the key structure identical
npm run dev        # scan-plugins merges into src/messages/ja.json
```

## 6.6 Fork hygiene

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `.gitignore` generated-file block at `nexibase/nexibase@f130490`.*

| Practice | Why | How |
|---|---|---|
| Keep `upstream` as a remote | Upstream ships roughly weekly; losing the remote means losing security fixes | `git remote rename origin upstream && git remote add origin <yours>` |
| Branch per brand, not per feature | A white-label fork is a long-lived branch; feature branches merge into it | `git checkout -b brand/v1` before the first edit |
| Never commit generated files | They are gitignored and regenerated on every build; committing them creates merge conflicts on every upstream pull | Check `.gitignore` lines for `_generated*`, `prisma/schema.prisma`, `src/messages/*.json` |
| Pin the dependency versions you tested | `next` is already pinned; `react`, `prisma` and `next-auth` are ranges | Commit `package-lock.json` and review `npm audit` on every upstream merge |
| Record your divergence | Six months later nobody remembers which files are yours | Keep a `BRAND.md` listing every file you changed and why |

## 6.7 Pre-change checklist

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: synthesis; each item maps to a documented failure mode in this bundle.*

- `git status` is clean and the generated files are present on disk (run `npm run dev` once).
- `prisma/schema.prisma` is gitignored and untracked — confirm with `git check-ignore -v`.
- A database backup exists before any migration (`mysqldump --single-transaction`).
- `withdrawal-policy.ts` exists in every plugin folder, even as an empty array — the build fails without it.
- The `@@index([email])` anchor is intact in `schema.base.prisma`.
- You know which admin screens are data (`Menu`, `WidgetPage`, `Setting`) and which are code.
- If you removed the demo widgets, you also removed their `PageWidget` seed rows.

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-07-white-label-and-ship-md"></a>

<!-- ===== file: 07-white-label-and-ship.md ===== -->

# 07 · White-Label and Ship

From clone to a branded, compliant, deployable product.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **RECOVERED** — the section lede below is the Atlas page lede, recovered from `src/pages/Ship.tsx` in the site bundle.*

The licence is MIT: clone it, change it, sell it, and keep the copyright notice. What follows is the ordering that matters — which files to touch, in what sequence, and which upstream behaviours will silently fight you if you get the order wrong. The single most common failure is rebranding before understanding the plugin compiler; the second most common is shipping the Korean-specific compliance and login defaults to a non-Korean audience.

## 7.1 White-label tasks

> *Provenance: **RECOVERED** — collection `whitelabel`, 21 records. Twelve are concrete tasks with a file and an effort estimate; nine are couplings with a proposed neutral seam.*

### Concrete tasks

| # | Task | File | Effort | Coupling |
|---|---|---|---|---|



### Couplings and their neutral seams

| # | Coupling | Severity | Proposed seam |
|---|---|---|---|
| 1 | **Site identity** | `none` | — |
| 2 | **Logo and favicon** | `low` | — |
| 3 | **Colour theme** | `none` | — |
| 4 | **Fine visual tuning** | `none` | — |
| 5 | **Header and footer chrome** | `low` | — |
| 6 | **Navigation** | `none` | — |
| 7 | **Homepage composition** | `none` | — |
| 8 | **Copy and translations** | `medium` | — |
| 9 | **Email templates** | `high` | — |
| 10 | **Legal documents** | `low` | — |
| 11 | **Social sign-in providers** | `medium` | — |
| 12 | **Remove the demo widgets and AI plugins** | `medium` | — |
| 20 | **Withdrawal policy and reason codes** | `high` | A ComplianceProfile interface with a per-jurisdiction reason-code set, an anonymisation template, and a configurable retention window. |
| 21 | **Core withdrawal policy** | `high` | Keep the policy contract, but generate it from a jurisdiction profile so the same platform can ship PIPA, GDPR and CCPA variants without a code change. |
| 22 | **Default site locale** | `medium` | Make the fallback locale a per-installation parameter chosen in the install wizard, with the core defaulting to 'en'. |
| 23 | **OAuth provider list** | `high` | A provider registry read from configuration, with verified-email linking required by default and account linking recorded in an audit log. |
| 24 | **Install seed data** | `medium` | Derive seed boards from a locale-neutral template with a translation dictionary, so a new language needs one file rather than two. |
| 25 | **MySQL type annotations** | `medium` | Move column type hints into a per-dialect generator profile and replace full-text search with a SearchPort interface. |
| 26 | **Middleware runtime** | `medium` | Read plugin state from an edge-compatible source (KV or a precomputed map) so the middleware stays runtime-agnostic. |
| 27 | **Search implementation** | `medium` | A SearchPort with a MySQL implementation today and a tsvector implementation for Postgres, with the same filter contract. |
| 28 | **Operator documentation** | `low` | Keep the operational intent but rewrite for your own deployment; delete deploy/home/ entirely so nobody can accidentally run it. |

### 1. Site identity

*branding*

Set the site name, description, canonical URL, keywords and verification tokens in Admin → Settings. These are Setting rows read by loadSiteSettings() with safe fallbacks, so they change at runtime with no rebuild.

**File:** `Admin → Settings / Setting table` · **Effort:** 5 min · **Coupling:** none

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #142 (ordinal 1), created 2026-11-09.*

---

### 2. Logo and favicon

*branding*

The site logo is stored in users.image and the real file lives under /uploads — it is a URL, not a database blob, so both the row and the asset must be replaced. The favicon is a static file at src/app/favicon.ico.

**File:** `users.image + public/uploads + src/app/favicon.ico` · **Effort:** 10 min · **Coupling:** low

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #143 (ordinal 2), created 2026-11-09.*

---

### 3. Colour theme

*branding*

Create src/themes/<brand>/theme.css as a set of CSS custom properties, plus an optional theme.meta.ts with a display name. Run the scanner; the theme appears in the admin picker. The application does not change.

**File:** `src/themes/<brand>/theme.css` · **Effort:** 30 min · **Coupling:** none

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #144 (ordinal 3), created 2026-11-09.*

---

### 4. Fine visual tuning

*branding*

Edit custom.css for runtime overrides — no build step, no redeploy. This is the fastest path to per-client visual tuning once the base theme exists.

**File:** `src/app/custom.example.css` · **Effort:** 10 min · **Coupling:** none

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #145 (ordinal 4), created 2026-11-09.*

---

### 5. Header and footer chrome

*branding*

Create src/layouts/<brand>/ containing Header.tsx and optionally HomePage.tsx and Footer.tsx. Any component you do not provide falls back to the default layout, so you can override just the header.

**File:** `src/layouts/<brand>/` · **Effort:** 1-2 h · **Coupling:** low

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #146 (ordinal 5), created 2026-11-09.*

---

### 6. Navigation

*branding*

Navigation is data, not code: create Menu rows with a position of header or footer, a tree of children, icons, sort order and visibility. Reordering is drag-and-drop in the admin.

**File:** `Menu table / Admin → Menus` · **Effort:** 30 min · **Coupling:** none

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #147 (ordinal 6), created 2026-11-09.*

---

### 7. Homepage composition

*branding*

Create a WidgetPage row with a slug and a layout template, then drag widgets into the top, center, bottom, left and right zones of the 12-column grid in the admin widget editor.

**File:** `WidgetPage + PageWidget / Admin → Pages` · **Effort:** 30 min · **Coupling:** none

Tags: `#task`, `#branding`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #148 (ordinal 7), created 2026-11-09.*

---

### 8. Copy and translations

*content*

A new install language needs two files: src/locales/{locale}.json and src/lib/install/seed-{locale}.ts. The scanner registers the pair automatically and the install wizard shows a new language button with zero code changes.

**File:** `src/locales/{locale}.json + src/lib/install/seed-{locale}.ts` · **Effort:** 2-4 h · **Coupling:** medium

Tags: `#task`, `#content`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #149 (ordinal 8), created 2026-11-09.*

---

### 9. Email templates

*content*

src/lib/email.ts is roughly 18KB of hardcoded Korean HTML for verification, notifications and order messages. Translation is not enough — these need to become templates with a shared layout and locale-keyed bodies.

**File:** `src/lib/email.ts` · **Effort:** 1 day · **Coupling:** high

Tags: `#task`, `#content`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #150 (ordinal 9), created 2026-11-09.*

---

### 10. Legal documents

*compliance*

Policies are versioned rows keyed by slug with an active flag. Publish a new version rather than editing the live one, so anyone who agreed to the previous version can still see it.

**File:** `Policy table / Admin → Policies` · **Effort:** 2 h · **Coupling:** low

Tags: `#task`, `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #151 (ordinal 10), created 2026-11-09.*

---

### 11. Social sign-in providers

*identity*

Google, Naver and Kakao are hardcoded in the auth options. A different market needs a different provider set, and Naver/Kakao require developer accounts you may not want to hold.

**File:** `src/lib/auth-options.ts` · **Effort:** 2-4 h · **Coupling:** medium

Tags: `#task`, `#identity`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #152 (ordinal 11), created 2026-11-09.*

---

### 12. Remove the demo widgets and AI plugins

*cleanup*

NexibaseHero, NexibaseHomeHero, NexibaseLandingHero, PgPromoSir and DemoGuide are site-specific widgets for nexibase.com. They live in src/widgets/ so they cannot be disabled — they must be deleted. The vibe-coding-recipes and polls plugins depend on the Anthropic SDK.

**File:** `src/widgets/* + src/plugins/vibe-coding-recipes + src/plugins/polls` · **Effort:** 1 h · **Coupling:** medium

Tags: `#task`, `#cleanup`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #153 (ordinal 12), created 2026-11-09.*

---

### 13. Withdrawal policy and reason codes

*compliance*

The reason vocabulary (rarely_used, no_feature, moved_service, privacy, other) and the anonymised nickname template are Korean-market shaped and live in the core withdrawal engine.

**Coupling:** high

**Neutral seam** — A ComplianceProfile interface with a per-jurisdiction reason-code set, an anonymisation template, and a configurable retention window.

Tags: `#coupling`, `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #154 (ordinal 20), created 2026-11-09.*

---

### 14. Core withdrawal policy

*compliance*

src/lib/core-withdrawal-policy.ts declares how every core model behaves on withdrawal. It is the authoritative list of what personal data the platform stores.

**Coupling:** high

**Neutral seam** — Keep the policy contract, but generate it from a jurisdiction profile so the same platform can ship PIPA, GDPR and CCPA variants without a code change.

Tags: `#coupling`, `#compliance`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #155 (ordinal 21), created 2026-11-09.*

---

### 15. Default site locale

*i18n*

site-settings.ts falls back to 'ko' when the setting is absent, and the install wizard seeds Korean boards and menus by default.

**Coupling:** medium

**Neutral seam** — Make the fallback locale a per-installation parameter chosen in the install wizard, with the core defaulting to 'en'.

Tags: `#coupling`, `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #156 (ordinal 22), created 2026-11-09.*

---

### 16. OAuth provider list

*identity*

Three providers are hardcoded and each one runs with allowDangerousEmailAccountLinking: true, which links accounts by unverified email match.

**Coupling:** high

**Neutral seam** — A provider registry read from configuration, with verified-email linking required by default and account linking recorded in an audit log.

Tags: `#coupling`, `#identity`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #157 (ordinal 23), created 2026-11-09.*

---

### 17. Install seed data

*i18n*

Every install language needs a matching seed file with translated board names, menu entries and default content. It is a second required file per locale, which is easy to forget.

**Coupling:** medium

**Neutral seam** — Derive seed boards from a locale-neutral template with a translation dictionary, so a new language needs one file rather than two.

Tags: `#coupling`, `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #158 (ordinal 24), created 2026-11-09.*

---

### 18. MySQL type annotations

*data*

@db.VarChar, @db.LongText and @db.Text appear throughout the core schema, and Post uses @@fulltext. These are MySQL-only constructs.

**Coupling:** medium

**Neutral seam** — Move column type hints into a per-dialect generator profile and replace full-text search with a SearchPort interface.

Tags: `#coupling`, `#data`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #159 (ordinal 25), created 2026-11-09.*

---

### 19. Middleware runtime

*ops*

src/proxy.ts imports Prisma directly, which forces the Node runtime for middleware and rules out an edge deployment.

**Coupling:** medium

**Neutral seam** — Read plugin state from an edge-compatible source (KV or a precomputed map) so the middleware stays runtime-agnostic.

Tags: `#coupling`, `#ops`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #160 (ordinal 26), created 2026-11-09.*

---

### 20. Search implementation

*data*

Search relies on MySQL FULLTEXT over post title and content, with a dedicated 17KB route handling filters.

**Coupling:** medium

**Neutral seam** — A SearchPort with a MySQL implementation today and a tsvector implementation for Postgres, with the same filter contract.

Tags: `#coupling`, `#data`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #161 (ordinal 27), created 2026-11-09.*

---

### 21. Operator documentation

*ops*

The AGENTS.md file and the deploy/home/ tooling are written in Korean and describe the maintainer's own production site. AGENTS.md explicitly forbids running that tooling for ordinary installs.

**Coupling:** low

**Neutral seam** — Keep the operational intent but rewrite for your own deployment; delete deploy/home/ entirely so nobody can accidentally run it.

Tags: `#coupling`, `#ops`

> *Provenance: **RECOVERED** — Atlas research DB, collection `whitelabel`, record #162 (ordinal 28), created 2026-11-09.*

## 7.2 Risk register

> *Provenance: **RECOVERED** — collection `risks`, 12 records with severity, likelihood and mitigation.*

| # | Risk | Severity | Likelihood |
|---|---|---|---|
| 1 | **Plugin source executes during your build** | `high` | `medium` |
| 2 | **Internal HTTP call on every plugin request** | `high` | `high` |
| 3 | **Serverless deployment loses uploaded media** | `high` | `high` |
| 4 | **Social account takeover via email linking** | `high` | `low` |
| 5 | **Prisma connection exhaustion on serverless** | `high` | `medium` |
| 6 | **Upstream release cadence outruns your fork** | `medium` | `high` |
| 7 | **Slug changes break the route tree until restart** | `medium` | `medium` |
| 8 | **Withdrawal phase 2 silently stops** | `high` | `medium` |
| 9 | **Korean-market compliance leaks into a foreign deployment** | `medium` | `high` |
| 10 | **Full-text search degrades for CJK** | `medium` | `medium` |
| 11 | **Missing end-to-end coverage hides regressions** | `medium` | `medium` |
| 12 | **Plugin model namespace collision** | `medium` | `medium` |

### 1. Plugin source executes during your build

*security*

scan-plugins.js evaluates admin menu and withdrawal policy arrays with new Function(). Any plugin repository you add to src/plugins/ executes its source during npm run build, with access to your CI environment and any secrets present there.

**Severity:** high · **Likelihood:** medium

**Mitigation** — Move those files to validated JSON (recommendation R02), and review plugin source before adding it. Never add a plugin from an unverified fork.

Tags: `#security`, `#supply-chain`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #184 (ordinal 1), created 2026-11-09.*

---

### 2. Internal HTTP call on every plugin request

*performance*

The middleware fetches the application's own /api/settings/plugin-status endpoint for each plugin slug on each matching request. Under load this multiplies latency and request volume, and on serverless it consumes a function invocation per page view.

**Severity:** high · **Likelihood:** high

**Mitigation** — Replace with an in-process lookup (R06) before you serve meaningful traffic. Monitor p95 latency on plugin routes.

Tags: `#performance`, `#middleware`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #185 (ordinal 2), created 2026-11-09.*

---

### 3. Serverless deployment loses uploaded media

*ops*

Uploads are written to the local filesystem under public/uploads. On an ephemeral serverless filesystem every uploaded image disappears on the next cold start or redeploy.

**Severity:** high · **Likelihood:** high

**Mitigation** — Implement the StorageDriver seam (R07) with an S3 or Supabase Storage driver before deploying to any serverless platform.

Tags: `#ops`, `#storage`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #186 (ordinal 3), created 2026-11-09.*

---

### 4. Social account takeover via email linking

*security*

All three OAuth providers run with allowDangerousEmailAccountLinking: true. An account created at a provider with someone else's email address inherits that local account, including its posts, orders and role.

**Severity:** high · **Likelihood:** low

**Mitigation** — Remove the flag and require explicit ownership confirmation before linking (R04). If you keep it, monitor for anomalous sign-ins in the login logs.

Tags: `#security`, `#auth`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #187 (ordinal 4), created 2026-11-09.*

---

### 5. Prisma connection exhaustion on serverless

*ops*

The Prisma client opens a MySQL connection per instance. Serverless platforms create many instances concurrently, which exhausts the database's connection limit and fails requests with connection errors.

**Severity:** high · **Likelihood:** medium

**Mitigation** — Use a connection pooler (RDS Proxy, PlanetScale, ProxySQL) or deploy the app as a long-running container on Fly, Railway or a VPS.

Tags: `#ops`, `#data`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #188 (ordinal 5), created 2026-11-09.*

---

### 6. Upstream release cadence outruns your fork

*community*

Upstream shipped roughly 35 releases in six months from a single maintainer. A fork that does not merge regularly accumulates a divergent codebase, and each later merge produces conflicts in the scanner, the middleware and the auth options.

**Severity:** medium · **Likelihood:** high

**Mitigation** — Merge monthly, keep the upstream remote configured, and resolve conflicts in the scanner early — a scanner conflict usually signals a deeper architectural change upstream.

Tags: `#community`, `#maintain`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #189 (ordinal 6), created 2026-11-09.*

---

### 7. Slug changes break the route tree until restart

*ops*

A plugin slug can be overridden in the database at runtime, but the App Router wrappers are generated at build time from the build-time slug. Until the process restarts, the database slug and the route tree disagree.

**Severity:** medium · **Likelihood:** medium

**Mitigation** — Treat slug changes as a deploy-time operation. Consider runtime slug resolution (R09-adjacent) if you expect frequent changes.

Tags: `#ops`, `#routing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #190 (ordinal 7), created 2026-11-09.*

---

### 8. Withdrawal phase 2 silently stops

*compliance*

The asynchronous half of account withdrawal runs from a cron script. If the scheduler is not configured — or stops — users are anonymised but their posts, comments and other personal data are never deleted, while the job rows sit in 'pending' forever.

**Severity:** high · **Likelihood:** medium

**Mitigation** — Schedule and monitor the withdrawal cron, alert on job rows stuck in 'pending' beyond a threshold, and test a full withdrawal end to end after every deploy.

Tags: `#compliance`, `#ops`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #191 (ordinal 8), created 2026-11-09.*

---

### 9. Korean-market compliance leaks into a foreign deployment

*compliance*

The withdrawal reason vocabulary, the anonymised nickname template, the default ko locale and the hardcoded Korean email templates all ship in the core. A deployment to a non-Korean audience inherits behaviour that was written for a different legal regime.

**Severity:** medium · **Likelihood:** high

**Mitigation** — Implement the ComplianceProfile abstraction (R05) before a non-Korean launch, and review the legal document set with counsel for your jurisdiction.

Tags: `#compliance`, `#i18n`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #192 (ordinal 9), created 2026-11-09.*

---

### 10. Full-text search degrades for CJK

*data*

Post search uses a MySQL FULLTEXT index. MySQL's default parser tokenises on whitespace, so Korean and Japanese text — which has no spaces — is indexed very poorly without an ngram parser configured at the server level.

**Severity:** medium · **Likelihood:** medium

**Mitigation** — Configure the MySQL ngram parser for CJK, or move to the SearchPort abstraction with a language-appropriate implementation.

Tags: `#data`, `#search`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #193 (ordinal 10), created 2026-11-09.*

---

### 11. Missing end-to-end coverage hides regressions

*community*

The test suite is unit-level only. A change to the plugin compiler, the middleware or the widget grid can break the site in ways no test notices, and upstream ships changes weekly.

**Severity:** medium · **Likelihood:** medium

**Mitigation** — Add a Playwright suite over install, sign-in, post, comment, withdraw and the admin widget editor (R12), and run it on every merge.

Tags: `#community`, `#testing`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #194 (ordinal 11), created 2026-11-09.*

---

### 12. Plugin model namespace collision

*data*

All plugin models share one flat namespace with no prefixing, and one shared migration history. Two plugins that choose the same model name break the build with a Prisma error, and no plugin author can ship a migration independently.

**Severity:** medium · **Likelihood:** medium

**Mitigation** — Adopt the namespacing and migration-coordination plan (R11) before onboarding third-party plugins, and add a collision check to the scanner with a clear error message.

Tags: `#data`, `#ecosystem`

> *Provenance: **RECOVERED** — Atlas research DB, collection `risks`, record #195 (ordinal 12), created 2026-11-09.*

## 7.3 The order that matters

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: derived from the Atlas runbook phases and the white-label coupling table; the ordering rationale is this bundle's.*

The Atlas's own warning is that rebranding before understanding the plugin compiler is the most common failure. Concretely, the safe order is:

| Order | Do this | Before this | Because |
|---|---|---|---|
| 1 | Get a stock install running end to end | Any rebrand | You need a known-good baseline to tell a rebrand bug from an upstream bug |
| 2 | Remove the demo widgets and AI plugins | Theme work | Deleting them later means redoing the homepage composition that referenced them |
| 3 | Write your locale and seed files | Visual rebrand | The install wizard seeds content; installing with the wrong locale seeds Korean boards you must then delete |
| 4 | Build the theme | Layout override | The layout consumes the theme tokens; overriding components before the tokens exist means doing it twice |
| 5 | Override the layout | Navigation | Header and footer components own the menu markup; changing menus first means re-doing the chrome |
| 6 | Compose navigation and homepage in Admin | Compliance | These are data, cheap to redo, and best done once the chrome exists |
| 7 | Write policies and audit withdrawal rules | Deploy | Legal text must exist before the first real user registers |
| 8 | Deploy, back up, monitor | — | Only after the above is the product representable to a customer |

## 7.4 MIT compliance checklist

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: `LICENSE` at `nexibase/nexibase@f130490` — MIT, Copyright © 2026 Nexibase.*

The licence permits forking, modifying, sublicensing, white-labeling and selling. It imposes three obligations, and all three survive a rename:

- **Keep the copyright notice.** `Copyright (c) 2026 Nexibase` must remain in the licence text you distribute. Removing the upstream name from the UI is fine; removing it from the licence is not.
- **Keep the licence text.** The full MIT permission notice must ship with every substantial portion of the software — in the repository, in the distributed bundle, and in the "licenses" screen if your product has one.
- **Do not use the upstream name to promote your product.** MIT grants no trademark rights. "Powered by NexiBase" is a courtesy, not a requirement; "NexiBase" as your product name is not permitted.

Practical consequence for a white-label fork: keep `LICENSE` at the repository root, add a `NOTICE`-style line in your own README crediting the upstream project, and delete the upstream demo assets (`src/widgets/Nexibase*`, `PgPromoSir`, `DemoGuide`) so the brand is not visible in the product.

## 7.5 Launch checklist

> *Provenance: **REGENERATED** — authored 2026-12-07 for this bundle. Evidence: synthesis of the runbook, risk register and white-label tasks.*

- `NEXTAUTH_SECRET` is a fresh 32-byte random value per environment (`openssl rand -base64 32`).
- `NEXTAUTH_URL` and `NEXT_PUBLIC_APP_URL` match the public HTTPS URL exactly.
- TLS terminates in front of Node and forwards `Host`, `X-Forwarded-Proto` and `X-Forwarded-For`.
- `public/uploads` is on a persistent volume and included in the same backup schedule as MySQL.
- The withdrawal cron (`cron:withdrawal-retry`, `cron:withdrawal-verify`) is scheduled and its jobs reach `done`.
- `deploy/home/` has been deleted.
- Policies for terms, privacy and any cookie notice exist as *active, versioned* `Policy` rows.
- The demo widgets are gone **and** their `PageWidget` seed rows are gone.
- A restore from backup has been tested on staging — not merely a backup taken.
- `npm run build` succeeds from a clean clone with no local generated files present.

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-08-more-agnostic-suggestions-md"></a>

<!-- ===== file: 08-more-agnostic-suggestions.md ===== -->

# 08 · More Agnostic Implementations

Sixteen further seams beyond R01–R13 — for forks that want a genuinely vendor-neutral platform.

*Bundle built 2026-12-07. Recovered content © the NexiBase Architecture Atlas research database (created 2026-11-09); regenerated content © this bundle. Upstream project: [`nexibase/nexibase`](https://github.com/nexibase/nexibase) (MIT).*

> *Provenance: **REGENERATED** — this entire file is new research written for this bundle on 2026-12-07. It is grounded in the repository at `nexibase/nexibase@f130490` and in the Atlas findings (F01–F12) and recommendations (R01–R13), but none of the sixteen suggestions below appears on the Atlas site.*

The Atlas stops at thirteen recommendations because thirteen is what the *current* codebase needs to become portable. This file goes one step further: what would a fork build if it intended to run NexiBase as a **product platform** — many tenants, many jurisdictions, third-party plugins — rather than as a single deployed site?

Each suggestion states the coupling it removes, the seam it introduces, a concrete sketch, an effort estimate and what it unlocks. Suggestions are ordered by dependency, not by value: A01–A05 make the build trustworthy, A06–A11 make the runtime portable, A12–A16 make the product multi-jurisdiction and multi-tenant.

## 8.1 Overview

| ID | Suggestion | Addresses | Effort | Payoff |
|---|---|---|---|---|
| A01 | **Dialect adapter packages** | `F03, R03, R11` | Large (2–3 weeks) | High |
| A02 | **Install profile as data** | `F05, R05, R08` | Medium (1–2 weeks) | High |
| A03 | **Manifest JSON Schema + generated types** | `F01, R01` | Small (3–5 days) | Medium-High |
| A04 | **Parse `plugin.ts` with a real parser** | `F01, R01` | Small-Medium (1 week) | Medium |
| A05 | **Content-addressed artifacts and a CI drift check** | `F10, R10` | Small (3–5 days) | Medium |
| A06 | **An edge-safe proxy** | `F06, R06` | Medium (1–2 weeks) | High |
| A07 | **Storage port with three drivers** | `F07, R07` | Medium (2 weeks) | High |
| A08 | **A `SearchPort` with pluggable engines** | `F03, risk #10` | Medium (2 weeks) | Medium-High |
| A09 | **Mail port and template pack** | `whitelabel #9, R05` | Medium (1–2 weeks) | High |
| A10 | **Schema-driven widget settings** | `R09` | Medium (1–2 weeks) | Medium |
| A11 | **Auth provider registry and policy RBAC** | `F04, R13, whitelabel #23` | Medium (1–2 weeks) | High |
| A12 | **Compliance profile packs** | `whitelabel #20, #21, R05` | Medium-Large (2–3 weeks) | High |
| A13 | **Decide the tenancy posture early** | `F11, R11` | Small now / Very large later | Strategic |
| A14 | **Observability port instead of operator scripts** | `whitelabel #28` | Medium (1 week) | Medium |
| A15 | **Extract core features into plugins, in order** | `R09, R12` | Large (3–4 weeks) | Very high (strategic) |
| A16 | **A versioned plugin SDK with semver** | `F09, R09, R12` | Large (3–4 weeks) | Very high |

## 8.2 The suggestions in detail

### A01 · Dialect adapter packages

**Addresses:** F03, R03, R11 · **Seam:** ``@nexibase/adapter-mysql` and `@nexibase/adapter-postgres`` · **Effort:** Large (2–3 weeks) · **Payoff:** High

Split `schema.base.prisma` into a portable core and a `dialect/mysql.prisma` fragment holding `@db.VarChar`, `@db.Text`, `@db.LongText` and `@@fulltext`. The scanner concatenates the fragment for the active dialect and emits `prisma/schema.prisma`.

```bash
// prisma/dialect/mysql.prisma  (concatenated only for MySQL)
// Post.body      String @db.LongText
// Post.title     String @db.VarChar(200)
// @@fulltext([title, content])

// prisma/dialect/postql.prisma  (concatenated only for Postgres)
// Post.body      String
// Post.title     String @db.VarChar(200)
// -- full-text handled by the SearchPort driver, not by the schema
```

*Unlocks:* Unlocks Postgres without forking the schema by hand.

---

### A02 · Install profile as data

**Addresses:** F05, R05, R08 · **Seam:** ``install/<profile>.json` + a typed `InstallProfile`` · **Effort:** Medium (1–2 weeks) · **Payoff:** High

Replace the hardcoded Korean defaults (`site_locale: 'ko'`, seeded Korean boards, Naver/Kakao providers) with a declarative profile selected in the install wizard: locale, compliance jurisdiction, auth providers, seed pack, default theme. The wizard becomes a form over data.

```bash
// install/profiles/korea.json
{
  "id": "korea",
  "defaultLocale": "ko",
  "compliance": "pipa",
  "authProviders": ["credentials", "google", "naver", "kakao"],
  "seedPack": "ko",
  "theme": "default"
}
```

*Unlocks:* Removes finding F05 at the root instead of patching each default.

---

### A03 · Manifest JSON Schema + generated types

**Addresses:** F01, R01 · **Seam:** ``plugin.manifest.schema.json` → `src/types/plugin-manifest.d.ts`` · **Effort:** Small (3–5 days) · **Payoff:** Medium-High

Publish the plugin manifest as JSON Schema, validate every `plugin.ts` at build, and code-generate the TypeScript type from the schema. This is the cheapest halfway house to R01: it keeps the text-parsed manifest but makes a malformed one a build error with a precise message.

```bash
// scripts/validate-manifest.mjs
import { validate } from '@nexibase/manifest-schema'
const result = validate(parsedPluginTs)
if (!result.ok) {
  console.error(`[plugins] ${folder}/plugin.ts: ${result.error}`)
  process.exit(1)
}
```

*Unlocks:* Turns silent mis-parses into named build failures before R01 lands.

---

### A04 · Parse `plugin.ts` with a real parser

**Addresses:** F01, R01 · **Seam:** ``esbuild` transform or `ts-morph` in the scanner` · **Effort:** Small-Medium (1 week) · **Payoff:** Medium

Before moving to an imported manifest (R01), replace the per-field regexes with a single AST parse of the object literal. Property order, quoting style and comments stop mattering immediately.

```bash
// scripts/scan-plugins.js (replacement for the regex block)
const { readFile } = await import('esbuild')
const ast = parse(sourceText)          // ts-morph
const props = ast.getDefaultExportObject()
const slug = props.getString('slug')   // throws with file + key on failure
```

*Unlocks:* Removes F01 without changing the plugin authoring experience.

---

### A05 · Content-addressed artifacts and a CI drift check

**Addresses:** F10, R10 · **Seam:** ``.nexibase/` output directory + `nexibase check` CI step` · **Effort:** Small (3–5 days) · **Payoff:** Medium

Write generated files outside `src/` (R10), key the scanner cache on a hash of its inputs, and add a CI step that fails when a committed artifact differs from a fresh generation. Dirty working trees and "works on my machine" builds both disappear.

```bash
# .github/workflows/ci.yml
- run: npm ci
- run: npm run build:scan      # regenerates .nexibase/
- run: git diff --exit-code -- .nexibase/ src/
```

*Unlocks:* Makes generated output auditable and cacheable in CI.

---

### A06 · An edge-safe proxy

**Addresses:** F06, R06 · **Seam:** `Build-time route table + runtime override from KV` · **Effort:** Medium (1–2 weeks) · **Payoff:** High

Emit `plugin-routes.json` at build time (slug → route prefixes → enabled-by-default), load it in the proxy without Prisma, and read live overrides from an edge-compatible store. Removes the self-HTTP call and unblocks Edge deployment in one move.

```bash
// src/proxy.ts (edge-safe)
import routeTable from '@/generated/plugin-routes.json'
const blocked = routeTable.filter(p => !isEnabled(p.slug))
if (blocked.some(p => path.startsWith(`/${locale}${p.prefix}`))) {
  return NextResponse.rewrite(new URL('/not-found', req.url))
}
```

*Unlocks:* Fixes the biggest latency liability and the Edge blocker together.

---

### A07 · Storage port with three drivers

**Addresses:** F07, R07 · **Seam:** ``StoragePort` + `LocalStorage` / `S3Storage` / `R2Storage`` · **Effort:** Medium (2 weeks) · **Payoff:** High

Store object keys, not filesystem paths, in the attachment tables. Serve through a signed-URL resolver. Local driver keeps the zero-dependency deploy; S3/R2 drivers make serverless viable.

```bash
// src/lib/storage/index.ts
export interface StoragePort {
  put(key: string, body: Buffer, mime: string): Promise<void>
  delete(key: string): Promise<void>
  url(key: string, ttlSeconds?: number): Promise<string>
}
```

*Unlocks:* Removes the serverless media loss risk (#3) without changing the local experience.

---

### A08 · A `SearchPort` with pluggable engines

**Addresses:** F03, risk #10 · **Seam:** ``SearchPort` + `MySqlFulltextSearch` / `MeilisearchSearch`` · **Effort:** Medium (2 weeks) · **Payoff:** Medium-High

The 17 KB `src/app/api/search/route.ts` becomes a thin controller over a port. A MySQL driver ships today; a Meilisearch or Typesense driver fixes CJK relevance, which MySQL FULLTEXT handles poorly.

```bash
export interface SearchPort {
  search(q: string, opts: SearchOptions): Promise<SearchPage>
  index(entity: 'post' | 'content' | 'faq', id: number): Promise<void>
}
```

*Unlocks:* Turns a monolithic route into a testable seam and fixes CJK search.

---

### A09 · Mail port and template pack

**Addresses:** whitelabel #9, R05 · **Seam:** ``MailPort` + `templates/<locale>/<event>.tsx`` · **Effort:** Medium (1–2 weeks) · **Payoff:** High

`src/lib/email.ts` is 17.8 KB of hardcoded Korean HTML. Replace it with locale-keyed templates and a provider port (SMTP via Nodemailer today, SES or Resend tomorrow). Translation stops being a foreground engineering task.

```bash
// src/lib/mail/index.ts
export interface MailPort {
  send(to: string, template: MailTemplate, vars: Record<string, unknown>): Promise<void>
}
```

*Unlocks:* Unblocks non-Korean launches; the single highest-value content change.

---

### A10 · Schema-driven widget settings

**Addresses:** R09 · **Seam:** `JSON-Schema `settingsSchema` + a generated form` · **Effort:** Medium (1–2 weeks) · **Payoff:** Medium

Today `settingsSchema` is an ad-hoc object rendered by hand-written admin forms. Making it a real JSON Schema lets any widget — including a remote one — expose editable settings with no admin code.

```bash
// widget meta
export default {
  title: 'Announcement Banner',
  defaultZone: 'top',
  defaultColSpan: 12,
  defaultRowSpan: 1,
  settingsSchema: {
    type: 'object',
    properties: { limit: { type: 'integer', default: 3, minimum: 1, maximum: 10 } },
  },
}
```

*Unlocks:* Precondition for third-party widget packs.

---

### A11 · Auth provider registry and policy RBAC

**Addresses:** F04, R13, whitelabel #23 · **Seam:** ``AuthProvider` registry + `Role`/`Permission` policy` · **Effort:** Medium (1–2 weeks) · **Payoff:** High

Google, Naver and Kakao are imported at the top of `auth-options.ts` with `allowDangerousEmailAccountLinking: true`. Replace the imports with a registry read from configuration, require verified email before linking, and record every link event in an audit table.

```bash
// src/lib/auth/registry.ts
export const providers = await loadProviders(process.env.AUTH_PROVIDERS?.split(',') ?? [])
// 'credentials,google' -> no Naver/Kakao imports in the bundle at all
```

*Unlocks:* Closes the account-takeover finding and makes providers a deploy-time choice.

---

### A12 · Compliance profile packs

**Addresses:** whitelabel #20, #21, R05 · **Seam:** ``src/compliance/<jurisdiction>.ts` + a data-export endpoint` · **Effort:** Medium-Large (2–3 weeks) · **Payoff:** High

Reason codes, retention windows and anonymisation templates are Korean-market shaped and live in the core withdrawal engine. Move them into per-jurisdiction packs (PIPA, GDPR, CCPA) and generate the withdrawal policy from the active pack.

```bash
// src/compliance/gdpr.ts
export const gdpr: ComplianceProfile = {
  reasonCodes: ['not_useful', 'privacy', 'moved', 'other'],
  anonymiseAs: 'deleted-user-####',
  retentionDays: { order: 2555, loginAttempt: 90 },
  exportEndpoint: '/api/me/export',
}
```

*Unlocks:* The difference between a Korean product and a product that ships in Korea.

---

### A13 · Decide the tenancy posture early

**Addresses:** F11, R11 · **Seam:** ``tenantId` on content models, added now` · **Effort:** Small now / Very large later · **Payoff:** Strategic

Adding a nullable `tenantId` to the twelve content models is cheap today and brutal after launch. Row-level tenancy with a Prisma client extension is the least invasive option; schema-per-tenant is cleaner but multiplies migrations.

```bash
// prisma/schema.base.prisma (additive, nullable)
model Post {
  // ...
  tenantId String? @db.VarChar(36)
  @@index([tenantId])
}
```

*Unlocks:* Cheap insurance; skipping it forecloses multi-tenant SaaS later.

---

### A14 · Observability port instead of operator scripts

**Addresses:** whitelabel #28 · **Seam:** `OpenTelemetry + structured logs; delete `deploy/home/`` · **Effort:** Medium (1 week) · **Payoff:** Medium

`deploy/home/` is a Korean-language deployment and audit harness for the maintainer's own site. Keep the *intent* (deploy, verify, audit) but express it as OpenTelemetry instrumentation, a health endpoint and a small CI workflow that any operator can read.

```bash
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    const { NodeSDK } = await import('@opentelemetry/sdk-node')
    // traces -> OTLP exporter; no project-specific scripts required
  }
}
```

*Unlocks:* Replaces an unmaintainable harness with a standard one.

---

### A15 · Extract core features into plugins, in order

**Addresses:** R09, R12 · **Seam:** ``faqs` → `contents` → `policies` → `boards`` · **Effort:** Large (3–4 weeks) · **Payoff:** Very high (strategic)

`src/features/` holds four product surfaces that cannot be disabled. Moving them behind the same manifest contract as `polls` proves the SDK works and turns "always-on core" into a choice. Start with FAQs: smallest schema, fewest touchpoints, clearest payoff.

```bash
src/plugins/faqs/
├── plugin.ts
├── withdrawal-policy.ts
├── schema.prisma          # Faq, FaqCategory, FaqFeedback, FaqView
├── routes/page.tsx
├── api/route.ts
└── admin/page.tsx
```

*Unlocks:* The single clearest signal that the plugin model is real.

---

### A16 · A versioned plugin SDK with semver

**Addresses:** F09, R09, R12 · **Seam:** ``@nexibase/plugin-sdk` + `nexibase-plugin-check`` · **Effort:** Large (3–4 weeks) · **Payoff:** Very high

Publish `definePlugin()`, typed capability flags, and a CLI that runs the conformance kit against a plugin folder in CI. Plugins declare the SDK range they support; the host warns or refuses on incompatibility instead of silently misbehaving.

```bash
// plugin.ts
import { definePlugin } from '@nexibase/plugin-sdk'

export default definePlugin({
  name: 'Announcements',
  slug: 'announcements',
  version: '1.0.0',
  sdk: '^1.0.0',
  capabilities: { routes: true, api: true, admin: true, widgets: true, schema: true },
})
```

*Unlocks:* Turns the convention into a contract that third parties can rely on.

---

## 8.3 Target architecture after A01–A16

```text
                    ┌──────────────────────────────────────────────┐
                    │                 install profile              │
                    │  locale · compliance · providers · seed pack │
                    └───────────────┬──────────────────────────────┘
                                    │
   ┌────────────────────────────────┼─────────────────────────────────┐
   │                                │                                 │
   ▼                                ▼                                 ▼
┌─────────────┐            ┌──────────────────┐             ┌──────────────────┐
│  Edge proxy │            │   App Router     │             │   Admin / CMS    │
│ (no Prisma) │───────────▶│  server + client │────────────▶│  pages + API     │
└─────┬───────┘            └────────┬─────────┘             └────────┬─────────┘
      │ route table (build-time)    │                                │
      │                             ▼                                │
      │                   ┌──────────────────┐                       │
      │                   │  Application core │                      │
      │                   │  boards · faqs ·  │                      │
      │                   │  policies · mail  │                      │
      │                   └───┬────┬────┬─────┘                       │
      │                       │    │    │                             │
      ▼                       ▼    │    ▼                             │
┌──────────────┐   ┌────────────┐ │ ┌──────────────┐   ┌──────────────────┐
│ plugin SDK   │   │ Repository │ │ │ SearchPort   │   │  StoragePort     │
│ (versioned)  │   │   seam     │ │ │ (FTS/Meili)  │   │  (local/S3/R2)   │
└──────┬───────┘   └─────┬──────┘ │ └──────┬───────┘   └────────┬─────────┘
       │                 │        │        │                    │
       ▼                 ▼        ▼        ▼                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     adapters (dialect · mail · auth · compliance)        │
└──────────────────────────────────────────────────────────────────────────┘
```

The important property of this diagram is that **every arrow crosses an interface that has a default implementation**. A fork can adopt A01 (Postgres) without adopting A07 (S3), or A09 (mail templates) without A12 (compliance packs). Nothing here is all-or-nothing — which is the whole point of an agnostic architecture.

## 8.4 What not to do

Three tempting moves that this bundle recommends against:

- **Do not rewrite the scanner in TypeScript on day one.** The scanner is 764 lines of plain Node with zero dependencies, which is exactly why it can run during `postinstall` before `node_modules` is complete. Port it *after* A03/A04 have removed the regex parsing, and keep a JavaScript entry point for the install path.
- **Do not introduce a plugin marketplace before A16.** Without a versioned SDK and a conformance kit, a marketplace is a supply-chain incident with a UI. F02 already shows what happens when plugin source runs during the build.
- **Do not namespace the database before A13.** `tenantId` and plugin-name prefixes are both schema changes; doing them in one migration is far cheaper than doing them in two.

## 8.5 Effort summary

| Horizon | Suggestions | Calendar estimate (one senior engineer) |
|---|---|---|
| Weeks 1–2 | A03, A04, A05 | ~2 weeks |
| Weeks 3–6 | A02, A06, A09, A11 | ~4 weeks |
| Weeks 7–10 | A07, A08, A10, A14 | ~4 weeks |
| Weeks 11–16 | A01, A12, A13, A15, A16 | ~6 weeks |

These are planning ranges, not commitments. The Atlas's own scoring (`recs` collection) puts the combined R01–R13 effort at roughly one engineer-quarter; A01–A16 roughly doubles that, which is the honest price of turning a product into a platform.

## How to read the provenance tags

Every block in this bundle carries exactly one of three tags:

| Tag | Meaning |
|---|---|
| **RECOVERED** | Text taken verbatim from the NexiBase Architecture Atlas research database (`/research.json`), the site's own content store. Nothing was reworded, summarised or reinterpreted. The tag names the collection and record id so the claim can be traced back to the original row. |
| **RECOVERED + VERIFIED** | A recovered claim that was re-checked against the upstream repository at commit `f130490` (`nexibase/nexibase`, 2026-10-26). The tag names the file and line that confirms or qualifies it. |
| **REGENERATED** | New research written for this bundle on 2026-12-07. It is grounded in the repository (file paths, line numbers, version strings) or in the live site, but the analysis, ordering and recommendations are this bundle's own work and are not present on the Atlas site. |

A fourth marker, **UNVERIFIED**, is used where a claim could not be confirmed from either
source; it is always stated explicitly rather than silently dropped.

---

<a id="file-SOURCES-md"></a>

<!-- ===== file: SOURCES.md ===== -->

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

---
