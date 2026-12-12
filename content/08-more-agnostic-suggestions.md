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
