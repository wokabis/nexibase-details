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
