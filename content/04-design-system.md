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
