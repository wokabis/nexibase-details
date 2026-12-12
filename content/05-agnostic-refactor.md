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
