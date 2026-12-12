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
