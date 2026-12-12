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
