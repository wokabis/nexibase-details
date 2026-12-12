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
