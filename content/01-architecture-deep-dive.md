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
