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
