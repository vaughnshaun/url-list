# Tasks: The Urlist — URL Collection Creation & Sharing

**Input**: Design documents from `/specs/002-urlist-core/`
**Prerequisites**: [plan.md](./plan.md) ✅ | [spec.md](./spec.md) ✅
**Tests**: Unit/integration test files not requested — no unit test tasks generated. T056 creates the E2E scaffold required by SC-001.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no in-flight dependencies)
- **[Story]**: User story label — US1, US2, US3
- All file paths are relative to the repository root

---

## Phase 0: Pre-Implementation

**Purpose**: One-time setup required before any code is written. Mandated by constitution §Branch & Version Control.

- [ ] T000 Create and push feature branch: `git checkout -b feat/002-urlist-core && git push -u origin feat/002-urlist-core`; all subsequent work for this feature MUST occur on this branch — direct commits to `main` are prohibited per the constitution

---

## Phase 1: Setup (Project Initialization)

**Purpose**: Bootstrap the Next.js application with all required tooling, configuration, shadcn/ui installation, and CI workflow.

> **Note on T055**: The CI workflow task carries ID T055 (high number) because it was added post-generation, but it belongs to this phase. Implementers scanning by ID will find it at the end of the Phase 6 range — look for it here in Phase 1 where it lives.

- [ ] T001 Initialize Next.js 14+ project with TypeScript strict mode in repo root (`npx create-next-app@latest . --typescript --tailwind --app --eslint`)
- [ ] T002 Install and configure shadcn/ui (`npx shadcn-ui@latest init`); accept defaults for `components/ui/` output dir
- [ ] T003 [P] Add required shadcn/ui components: `button`, `input`, `label`, `dialog`, `alert-dialog`, `badge`, `toast` (`npx shadcn-ui@latest add …`)
- [ ] T004 [P] Install `pg` and `@types/pg` for the node-postgres driver; install `zod`; install `next-auth@4` (pin to major version 4 — do NOT install `next-auth@5` / Auth.js v5 as the codebase uses NextAuth v4 APIs throughout: `getServerSession`, `SessionProvider`, `session.strategy: 'database'`)
- [ ] T005 [P] Create `.env.local` with `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL` placeholders; add `.env.local` to `.gitignore`
- [ ] T006 Update `tsconfig.json` to confirm `strict: true`, `paths` aliases (`@/*` → `./*`)
- [ ] T055 [P] Create `.github/workflows/ci.yml` — minimal GitHub Actions workflow triggered on every push and pull request: steps are `npm ci`, `npx tsc --noEmit`, `npm run lint`; placing CI in Phase 1 ensures all subsequent PRs have coverage from the first commit; satisfies the constitution Quality Gate requiring at least one passing CI check before any PR from this feature branch may be merged; after committing this file, verify the workflow appears active on the branch in GitHub Actions — this is the final verification step for branch setup (originally noted in T000)

**Checkpoint**: `npm run dev` starts without TS errors; shadcn/ui `Button` can be imported in a test page; CI workflow file is committed to the branch.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: DB pool, migrations, shared TypeScript types, and utility libraries that every user story depends on. No user story work begins until this phase is complete.

- [ ] T007 Create `db/pool.ts` — singleton `pg.Pool` using `DATABASE_URL`; max 10 connections; export default pool
- [ ] T008 Create migration `db/migrations/001_create_lists.sql` — `lists` table with all columns, constraints, and indexes per plan.md; also create companion rollback file `db/migrations/001_drop_lists.sql` containing `DROP TABLE IF EXISTS lists CASCADE` (constitution schema rules require a rollback migration for every forward migration)
- [ ] T009 Create migration `db/migrations/002_create_url_entries.sql` — `url_entries` table with FK, constraints, and indexes per plan.md; also create companion rollback file `db/migrations/002_drop_url_entries.sql` containing `DROP TABLE IF EXISTS url_entries` (rollback must run before `001_drop_lists.sql` when rolling back both migrations)
- [ ] T010 Create migration `db/migrations/003_add_user_id_fk.sql` — adds `user_id` FK constraint to `lists` referencing NextAuth `users` table; **⚠ deferred migration**: this file must NOT be executed until after T020 (NextAuth adapter) has provisioned the `users` table; add a guard comment at the top: `-- DEFERRED: run after NextAuth adapter tables are created (see T020)`; also create companion rollback file `db/migrations/003_drop_user_id_fk.sql` containing `ALTER TABLE lists DROP CONSTRAINT IF EXISTS fk_lists_user_id; DROP INDEX IF EXISTS idx_lists_user_id;` (constitution schema rules require a rollback migration for every forward migration; this rollback is also deferred — execute only after migration 003 has been applied)
- [ ] T011 Create a `db/migrate.ts` script that runs all `.sql` files in `db/migrations/` in order against `DATABASE_URL`; add `"db:migrate"` npm script and a `"db:migrate:base"` variant that runs only migrations 001–002 (safe before T020); document in the script that migration 003 requires the NextAuth `users` table to exist first
- [ ] T012 [P] Create `types/list.ts` — export `ListState`, `ListRow`, `List` interfaces per plan.md
- [ ] T013 [P] Create `types/url-entry.ts` — export `EnrichmentStatus`, `UrlEntryRow`, `UrlEntry` interfaces per plan.md
- [ ] T014 [P] Create `types/enrichment.ts` — export `EnrichmentResult` interface
- [ ] T015 [P] Create `lib/token.ts` — export `generateOwnerToken(): string` using `crypto.randomBytes(32).toString('hex')`
- [ ] T016 [P] Create `lib/enrich.ts` — export `fetchEnrichment(url: string): Promise<EnrichmentResult>` with 5 s `AbortController` timeout; `parseMetaTags` helper extracts `og:title`, `<title>`, `og:description`, `<meta name="description">`; returns `{ title: null, description: null }` on any failure
- [ ] T017 [P] Create `lib/slug.ts` — export `generateUniqueSlug(maxAttempts?: number): Promise<string>` (adjective-noun-4digit, 10-attempt retry calling `slugExists`); export `validateSlug(slug: string): { valid: boolean; reason?: string }` (regex, min 3, max 60, reserved word check per plan.md)
- [ ] T018 Create `db/queries/lists.ts` — implement all 8 query functions per plan.md using parameterized `$n` placeholders; import from `db/pool`; explicitly type all return values using `ListRow`
- [ ] T019 Create `db/queries/url-entries.ts` — implement all 5 query functions per plan.md; every mutating query scopes by `list_id` in addition to entry `id`; explicitly type return values using `UrlEntryRow`; in `addUrlEntry`, compute `display_order` internally using a subquery — `(SELECT COALESCE(MAX(display_order), -1) + 1 FROM url_entries WHERE list_id = $1)` — so the value is computed atomically at the DB level, eliminating the race condition that would arise from a separate `SELECT MAX` round-trip in application code; remove any application-level `display_order` pre-computation from `addUrlAction` (T028)
- [ ] T020 Configure **NextAuth.js v4** (`next-auth@4`, installed in T004): create `app/api/auth/[...nextauth]/route.ts`; add at least one OAuth provider (GitHub is the default — configure `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET`; any NextAuth-compatible OAuth provider may be substituted by updating the provider array without changes to any other file); set `session: { strategy: 'database' }` in the NextAuth config object (v4 config syntax); wire up the database adapter using `DATABASE_URL`; install and use `@auth/pg-adapter` — this is the Auth.js universal pg adapter, ORM-free, compatible with NextAuth v4; **Prisma and Drizzle adapters are strictly prohibited per Constitution IV**; all session reads throughout the codebase use `getServerSession(authOptions)` (the NextAuth v4 API) — do **NOT** use the Auth.js v5 `auth()` helper anywhere; create `types/next-auth.d.ts` with a module augmentation that adds `id: string` to the session user type (`declare module 'next-auth' { interface Session { user: { id: string } & DefaultSession['user'] } }`) — required so that `session.user.id` resolves without TypeScript errors in T045 (`app/dashboard/page.tsx`); without this augmentation `tsc --noEmit` will fail at T053
- [ ] T021 Create root `app/layout.tsx` with `SessionProvider` wrapper for NextAuth, Tailwind base styles import, and global `<Toaster>` for shadcn/ui toast notifications
- [ ] T022 Create `app/globals.css` with Tailwind directives (`@tailwind base/components/utilities`) and any shadcn/ui CSS variable overrides

**Checkpoint**: `npm run db:migrate:base` succeeds against a local Postgres instance (runs migrations 001–002 only; migration 003 is deferred until T020 provisions the NextAuth tables — run `npm run db:migrate` only after T020 completes); all types compile with `tsc --noEmit`; NextAuth session endpoint responds at `/api/auth/session`.

---

## Phase 3: User Story 1 — Create a List and Add URLs (Priority: P1) 🎯 MVP

**Goal**: A creator can open the app, create a named list, add URLs (enriched with title + description), edit or delete individual entries, and delete the entire list — without publishing or sharing.

**Independent Test**: Open the app → click "Create new list" → enter name → add 3 URLs → verify each shows title/description → edit one URL → delete one URL → delete the entire list. All operations succeed; no publishing required.

- [ ] T023 [US1] Create `CreateListSchema` Zod schema and `createListAction` Server Action in `app/(marketing)/actions.ts` — generates `ownerToken`, calls `getServerSession(authOptions)` — if a session exists passes `session.user.id` as `userId` to `createList()`, otherwise passes `null` (so registered users' lists are linked to their account and visible in T045's dashboard query), inserts into `lists`, redirects to `/list/[token]`; define the schema in `actions.ts` (server-side file), not inside `CreateListForm.tsx`, to avoid bundling Zod into the client bundle; the form may import and re-export the schema for client-side pre-validation via a named export; **Management URL delivery**: after creation the browser navigates to `/list/[token]` — the URL bar is the explicit delivery mechanism for the anonymous management credential (the spec's "private management token/link"); add a dismissible `Alert` (shadcn/ui) at the top of the management page (`app/(manage)/list/[token]/page.tsx`, implemented in T033) with copy: "This URL is your only way back to manage this list — bookmark it or copy it now."; render this alert only when the list has no `user_id` (i.e., the creator is anonymous) and the list `state` is `draft`; this satisfies the spec assumption that anonymous creators "receive" the management link at creation time rather than merely landing on it silently
- [ ] T024 [US1] Create client component `app/(marketing)/_components/CreateListForm.tsx` — shadcn/ui `Input` + `Button`; calls `createListAction` on submit; shows loading state; displays validation error inline
- [ ] T025 [US1] Create `app/(marketing)/page.tsx` — Server Component landing page; renders headline copy and `CreateListForm`; uses `(marketing)` route group layout
- [ ] T026 [US1] Create `app/(marketing)/layout.tsx` — minimal layout for the marketing group (no management chrome)
- [ ] T027 [US1] Create `app/(manage)/layout.tsx` — layout for the management route group (navigation chrome, session-aware header)
- [ ] T028 [US1] Create Zod schemas (`AddUrlSchema`, `UpdateUrlSchema`, `DeleteUrlSchema`, `DeleteListSchema`) and Server Actions `addUrlAction`, `updateUrlAction`, `deleteUrlAction`, `deleteListAction` in `app/(manage)/list/[token]/actions.ts` — each action validates input with Zod, verifies `owner_token` ownership, performs DB mutation, calls `touchList`, calls `revalidatePath(\`/list/${token}\`)` immediately after mutation (do not defer to T050) so the management Server Component reflects changes without a full reload, returns `{ success, data } | { success: false, error }` discriminated union; `addUrlAction` does NOT pass `display_order` — `addUrlEntry` (T019) computes it atomically via a subquery, eliminating application-level race conditions (do not add a `display_order` argument to the call site or function signature); `addUrlAction` and `updateUrlAction` (when URL changes) must wrap `setEnrichment` + `touchList` in a `pg` transaction per Constitution IV; `updateUrlAction` (when URL unchanged) must wrap `updateUrlEntry` + `touchList` in a `pg` transaction per Constitution IV; `deleteUrlAction` must wrap `deleteUrlEntry` + `touchList` in a single `pg` transaction per Constitution IV — two writes require a transaction; the entry must never be deleted without advancing `updated_at`, and vice versa; on transaction failure return `{ success: false, error: 'Failed to delete entry.' }` and leave the entry intact; do NOT call `touchList` outside the transaction for this action
- [ ] T029 [US1] Wire `addUrlAction` to call `fetchEnrichment(url)` inline (awaited) after inserting the entry; update the entry with `setEnrichment`; handle enrichment failure gracefully (entry stays saved with `enrichment_status: 'failed'`)
- [ ] T030 [US1] Create client component `app/(manage)/list/[token]/_components/AddUrlForm.tsx` — shadcn/ui `Input` + `Button`; calls `addUrlAction(token, url)`; shows spinner during submission; displays inline error from action result
- [ ] T031 [US1] Create client component `app/(manage)/list/[token]/_components/UrlEntryRow.tsx` — displays URL entry title, description, and raw URL; renders a shadcn/ui `Badge` for `enrichment_status`; toggles between read mode and inline edit mode; edit mode shows `Input` fields for `url`, `title`, `description` with a save `Button` that calls `updateUrlAction`; delete `Button` calls `deleteUrlAction` with a shadcn/ui `AlertDialog` confirmation
- [ ] T032 [US1] Create client component `app/(manage)/list/[token]/_components/DeleteListButton.tsx` — shadcn/ui `AlertDialog` with confirm prompt; calls `deleteListAction(token)` on confirm; shows loading state
- [ ] T033 [US1] Create `app/(manage)/list/[token]/page.tsx` — Server Component; fetches list by token (`getListByToken`) — calls `notFound()` if missing; fetches entries (`getEntriesByListId`); renders list name, state `Badge`, `AddUrlForm`, array of `UrlEntryRow`, and `DeleteListButton`; passes `PublishDialog` placeholder (stubbed until Phase 4)
- [ ] T034 [US1] Create `app/(manage)/list/[token]/loading.tsx` — skeleton loading state for the management view using shadcn/ui skeleton primitives
- [ ] T035 [US1] Create `app/(manage)/list/[token]/error.tsx` — error boundary component showing a generic error message with retry option

**Checkpoint — US1**: Create a list, add 3 URLs — verify that each entry displays its fetched **title and description** (enrichment result visible, not just a pending spinner) before marking this checkpoint passed; edit one URL entry, delete one URL entry, delete the entire list. No publish flow required. All CRUD operations reflect immediately without full-page reload. **T028 and T029 must both be complete before this checkpoint can be verified** — T029 wires enrichment into `addUrlAction` and its absence renders FR-004 and SC-002 untestable.

---

## Phase 4: User Story 2 — Publish and Share a List (Priority: P2)

**Goal**: A creator can publish their list at a chosen or auto-generated slug, receive a shareable public URL, and copy it to clipboard. The management view shows a "Copy link" control once published.

**Independent Test**: Take a list with at least one URL → click Publish → accept auto-generated slug or enter "my-resources" → verify public URL `/{slug}` is displayed → click "Copy link" → verify clipboard contains correct URL → attempt to publish a second list with slug "my-resources" → verify conflict error is shown.

- [ ] T036 [US2] Add `PublishListSchema` Zod schema and `publishListAction` Server Action to `app/(manage)/list/[token]/actions.ts` — validates slug format, calls `validateSlug`, checks `slugExists`, verifies list has ≥1 entry, updates `state = 'published'` and `slug`, catches PostgreSQL error code `23505` (unique constraint violation on `slug`) and returns `{ success: false, error: 'Slug already taken — please choose another.' }` to satisfy SC-005 even under concurrent race conditions, calls `revalidatePath(\`/list/${token}\`)` to refresh the management view and `revalidatePath(\`/${slug}\`)` to prime the public view cache, returns `{ publicUrl }`
- [ ] T037 [US2] Add `getSuggestedSlugAction` Server Action to `app/(manage)/list/[token]/actions.ts` — calls `generateUniqueSlug()` from `lib/slug.ts` and returns `{ slug: string }`; wrap the call in a try/catch — if `generateUniqueSlug` exhausts all 10 retry attempts and throws `Error: Slug generation exhausted`, catch the error and return `{ success: false, error: 'Unable to generate a slug suggestion — please enter one manually.' }` so the caller can handle it gracefully rather than receiving an unhandled 500; use a Server Action (not a Route Handler) to comply with Constitution II, which prohibits Client Components from calling internal API routes when a Server Action is viable
- [ ] T039 [US2] Create client component `app/(manage)/list/[token]/_components/PublishDialog.tsx` — shadcn/ui `Dialog`; on open calls `getSuggestedSlugAction()` (Server Action, not a `fetch` call) to obtain a suggested slug — if the action returns `{ success: false }` (slug generation exhausted), leave the slug input empty and display an inline message: "Could not generate a suggestion — please enter a slug manually"; renders shadcn/ui `Input` pre-filled with the suggestion when available; user can override; inline `validateSlug` feedback on change; "Publish" `Button` calls `publishListAction(token, slug)`; shows server-side conflict error inline if slug taken; on success displays the public URL inside the dialog for confirmation, then closes the dialog — the management page re-renders via `revalidatePath` and shows `CopyLinkButton`. **Calling-pattern constraints** (all required for constitution compliance): invoke `getSuggestedSlugAction` via `useTransition`; call it inside `startTransition` triggered from the dialog's `onOpenChange` handler; show a Lucide `Loader2` spinner (`animate-spin`) while the transition is pending; **`useEffect` MUST NOT be used for this data load** (Constitution II prohibits Client Components from fetching data via `useEffect` when a Server Action is viable); `app/api/suggest-slug/route.ts` must NOT be created (Server Action is the compliant approach per Constitution II)
- [ ] T040 [US2] Create client component `app/(manage)/list/[token]/_components/CopyLinkButton.tsx` — shadcn/ui `Button`; uses `navigator.clipboard.writeText(url)` on click; toggles the button label to "Copied!" for 2 s on success (no Toast — label-toggle feedback is sufficient and avoids duplicate UI noise; the shadcn/ui `toast` import is not needed in this component); if the clipboard API is unavailable (e.g., non-HTTPS context), display an inline error message below the button rather than a Toast
- [ ] T041 [US2] Update `app/(manage)/list/[token]/page.tsx` to replace the `PublishDialog` stub: render `PublishDialog` when `state === 'draft'`; render `CopyLinkButton` with the full public URL when `state === 'published'`; **⚠ File coordination**: T023 also modifies this file (adds the anonymous-creator Alert) — ensure T023 is complete before beginning T041 to avoid merge conflicts

**Checkpoint — US2**: Publish a list with both auto-generated and custom slugs; verify slug conflict error; verify "Copy link" copies the correct URL. US1 workflows continue to function.

---

## Phase 5: User Story 3 — View a Shared List (Priority: P3)

**Goal**: Anyone with the public URL can view the published list — list name, last-updated timestamp, all URL entries with title/description, and clickable links to each URL. No login required.

**Independent Test**: Navigate to `/{slug}` in an incognito window → verify list name, last-updated time, and all entries are visible → click one entry link → verify it opens the target in a new tab → navigate to `/{nonexistent-slug}` → verify "not found" message.

- [ ] T042 [US3] Create `app/[slug]/page.tsx` — Server Component; calls `getListBySlug(slug)`; if not found calls `notFound()`; calls `getEntriesByListId`; renders list name, formatted `updated_at` timestamp ("Last updated …"), and a list of URL entry cards each with title, description (or raw URL fallback), and an `<a href={url} target="_blank" rel="noopener noreferrer">` external link `Button`; exports `generateMetadata` using list name + first 3 entry titles for SEO
- [ ] T043 [US3] Create `app/[slug]/not-found.tsx` — renders a clear "List not found" message with a CTA link back to the home page to create a new list
- [ ] T044 [US3] Create `app/[slug]/loading.tsx` — skeleton loading state for the public list view

**Checkpoint — US3**: Shared list is fully readable in an incognito window; external links open in new tabs; `/{nonexistent}` shows the not-found page. No login prompt appears.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Registered-user dashboard, `app/not-found.tsx` fallback, performance, and production-readiness.

- [ ] T045 [P] ⚠ **Deploy dependency: T048 must be complete before this page is deployed.** Auth enforcement for `/dashboard` is entirely delegated to `middleware.ts` (T048) — deploying T045 without T048 leaves the dashboard route unprotected. Create `app/dashboard/page.tsx` — Server Component; reads NextAuth session via `getServerSession(authOptions)` (NextAuth v4 API); auth enforcement (redirect to `/` when no session) is handled exclusively by `middleware.ts` (T048) — do NOT add a redundant redirect in this file; use `getServerSession` here only to retrieve `session.user.id` for the `getListsByUserId` query; renders table/list of owned lists with list name, state badge, link to management view `/list/[token]`, and public URL if published; **⚠ Dependency**: requires T020 (NextAuth tables) to have succeeded AND migration 003 (T010) to have been applied via `npm run db:migrate` — the `user_id` FK will be absent otherwise and `getListsByUserId` will fail at runtime
- [ ] T046 [P] Create `app/dashboard/loading.tsx` — skeleton loading state for the dashboard
- [ ] T047 [P] Create `app/not-found.tsx` — global 404 fallback page for any unmatched route
- [ ] T048 [P] ⚠ **T045 (`app/dashboard/page.tsx`) cannot be deployed without this task — complete T048 before merging any PR that includes T045.** Create `middleware.ts` — protect `/dashboard` routes; redirect to `/` if NextAuth session is absent; allow all other routes through; export `config = { matcher: ['/dashboard/:path*'] }` to scope middleware execution to dashboard routes only — without a matcher, Next.js middleware runs on every request including static assets and `/_next/*` paths, causing unnecessary overhead
- [ ] T049 [P] Add `export const dynamic = 'force-dynamic'` to management page (`app/(manage)/list/[token]/page.tsx`) and dashboard page to prevent accidental static caching of user-specific data
- [ ] T050 Audit `publishListAction` (T036) and `getSuggestedSlugAction` (T037) for `revalidatePath`/`revalidateTag` coverage; ensure no cache invalidation step is missing before marking each action complete; **T028 Phase 3 actions are already compliant** (they call `revalidatePath` inline per their task spec) and are excluded from this audit; **no new mutation Server Actions are introduced in Phase 6** (T045 is read-only, T046–T049 are non-data) — the prior "Phase 6 onward" clause was a no-op and has been removed
- [ ] T051 [P] Add `export const metadata` to `app/(marketing)/page.tsx` with site title, description, and OG image defaults for social sharing previews of the landing page
- [ ] T052 [P] Update `app/(manage)/list/[token]/_components/UrlEntryRow.tsx` to show a "No preview available" indicator (muted text, link icon only) when `enrichment_status === 'failed'`, and a spinner/loading indicator when `enrichment_status === 'pending'`
- [ ] T053 Final integration pass: run `tsc --noEmit`; resolve all TypeScript errors; ensure no `any` types; verify no `components/ui/` files were manually edited; confirm no SQL string interpolation exists anywhere in `db/queries/`; manually verify the post-publish edit loop (FR-017): publish a list, add a new URL entry to the now-published list, confirm the public view at `/{slug}` reflects the new entry and the `last updated` timestamp has advanced — this path is easily missed in isolated per-story testing
- [ ] T054 [P] Address SC-003 (public page readable within 2 s / LCP ≤2 s): add `export const revalidate = 60` to `app/[slug]/page.tsx` for ISR caching; run `next build && next start` and verify the public list page achieves **LCP ≤2 s** in Lighthouse lab conditions (use Lighthouse CLI: `npx lighthouse http://localhost:3000/{slug} --only-categories=performance --output=json`; confirm `largest-contentful-paint.numericValue ≤ 2000`); a Lighthouse Performance score ≥90 is the composite proxy for this criterion but the LCP metric is the primary gate; document caching strategy and the Lighthouse result in a comment at the top of the page file
- [ ] T056 [P] **E2E scaffold placeholder**: create `e2e/` directory with a `playwright.config.ts` (configured to target `http://localhost:3000`; test directory `e2e/`; reporter `list`) and an `e2e/README.md` documenting the three intended Playwright test scenarios with their target file names: `create-list.spec.ts` (P1: create list, add URLs, edit/delete entries), `publish-share.spec.ts` (P2: publish list, copy link, slug conflict), `view-list.spec.ts` (P3: view shared list, click links, not-found page); also note in the README that SC-004 (95% uptime) is tracked at infrastructure/deployment level — not in this test suite; actual `.spec.ts` files are out of scope for this iteration; add a `"test:e2e"` npm script (`playwright test`) so the CI workflow (T055) can enable it with a single line change when tests are authored; resolves the E2E deferral noted in SC-001

---

## Dependencies (Story Completion Order)

```
Phase 0 (Pre-Implementation — branch creation)
    └── Phase 1 (Setup)
        └── Phase 2 (Foundational)
                ├── Phase 3 (US1 — Create & Manage) ← MVP: deliverable on its own
                │       └── Phase 4 (US2 — Publish & Share)
                │               └── Phase 5 (US3 — Public View) ← closes the sharing loop
                └── Phase 6 (Polish) ← can begin in parallel with Phase 4 and 5
```

**US1 → US2 dependency**: `publishListAction` depends on the `lists` and `url_entries` DB layer completed in Phase 2 and the management view from Phase 3 (the Publish button lives in the management page).

**US2 → US3 dependency**: The public view (`/[slug]`) at Phase 5 requires that published slugs can exist — i.e., Phase 4 must complete first.

**US3 has no UI dependency on US1 or US2** beyond the DB layer — the public view page itself can be implemented in isolation once a published list row exists in the DB.

---

## Parallel Execution Opportunities

### Within Phase 2 (after T007–T011 complete):
- T012, T013, T014, T015, T016, T017 can all run in parallel (independent files in `types/` and `lib/`)
- T018 and T019 can run in parallel (different query files)
- T020, T021, T022 can run in parallel (NextAuth setup, layouts, CSS)

### Within Phase 3 (after Phase 2 checkpoint):
- T030, T031, T032 can run in parallel (independent client components)
- T034, T035 can run in parallel (loading and error boundaries)
- T023 must complete before T033 (page component needs the Server Action)
- T028 must complete before T030, T031, T032 (client components call these Server Actions)

### Within Phase 4:
- T037 can run in parallel with T036 (adds a separate function to `actions.ts`; coordinate to avoid merge conflicts on the same file)
- T036 and T037 must both complete before T039 (the dialog calls both `publishListAction` and `getSuggestedSlugAction`; T039 description now includes the calling-pattern constraints previously in T038)

### Phase 6:
- T045–T052, T054, T056 are all independent and can run in parallel (T050 and T053 are sequential — they require prior tasks to be complete)

---

## Implementation Strategy

### Suggested MVP Scope (Phase 1 + Phase 2 + Phase 3 only)

Deliver User Story 1 first. A creator can create a list, add/edit/delete URLs with enrichment, and delete the list. This is a fully functional private link organiser — demonstrable and testable without publishing or sharing. It validates the DB stack, Server Actions pattern, enrichment pipeline, and management UI.

| Phase | Stories Delivered | Independently Demonstrable? |
|-------|------------------|-----------------------------|
| 0 | Branch setup | ✅ Required by constitution — do first |
| 1 + 2 + 3 | US1 (Create & Manage) | ✅ Yes — private list creation and curation |
| + 4 | US2 (Publish & Share) | ✅ Yes — creator can share a link |
| + 5 | US3 (Public View) | ✅ Yes — full user journey end to end |
| + 6 | Polish + Dashboard | ✅ Yes — registered user experience |

---

## Task Count Summary

| Phase | Tasks | Parallelizable |
|-------|-------|----------------|
| Phase 0: Pre-Implementation | 1 (T000) | 0 |
| Phase 1: Setup | 7 (T001–T006, T055) | 4 |
| Phase 2: Foundational | 16 (T007–T022) | 10 |
| Phase 3: US1 | 13 (T023–T035) | 5 |
| Phase 4: US2 | 5 (T036–T037, T039–T041) | 1 |
| Phase 5: US3 | 3 (T042–T044) | 2 |
| Phase 6: Polish | 11 (T045–T054, T056) | 9 |
| **Total** | **56** | **31 (55%)** |
