# Tasks: The Urlist — URL Collection Creation & Sharing

**Input**: Design documents from `/specs/002-urlist-core/`
**Prerequisites**: [plan.md](./plan.md) ✅ | [spec.md](./spec.md) ✅
**Tests**: Not requested — no test tasks generated.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no in-flight dependencies)
- **[Story]**: User story label — US1, US2, US3
- All file paths are relative to the repository root

---

## Phase 1: Setup (Project Initialization)

**Purpose**: Bootstrap the Next.js application with all required tooling, configuration, and shadcn/ui installation.

- [ ] T001 Initialize Next.js 14+ project with TypeScript strict mode in repo root (`npx create-next-app@latest . --typescript --tailwind --app --eslint`)
- [ ] T002 Install and configure shadcn/ui (`npx shadcn-ui@latest init`); accept defaults for `components/ui/` output dir
- [ ] T003 [P] Add required shadcn/ui components: `button`, `input`, `label`, `dialog`, `alert-dialog`, `badge`, `toast` (`npx shadcn-ui@latest add …`)
- [ ] T004 [P] Install `pg` and `@types/pg` for the node-postgres driver; install `zod`; install `next-auth`
- [ ] T005 [P] Create `.env.local` with `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL` placeholders; add `.env.local` to `.gitignore`
- [ ] T006 Update `tsconfig.json` to confirm `strict: true`, `paths` aliases (`@/*` → `./*`)

**Checkpoint**: `npm run dev` starts without TS errors; shadcn/ui `Button` can be imported in a test page.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: DB pool, migrations, shared TypeScript types, and utility libraries that every user story depends on. No user story work begins until this phase is complete.

- [ ] T007 Create `db/pool.ts` — singleton `pg.Pool` using `DATABASE_URL`; max 10 connections; export default pool
- [ ] T008 Create migration `db/migrations/001_create_lists.sql` — `lists` table with all columns, constraints, and indexes per plan.md
- [ ] T009 Create migration `db/migrations/002_create_url_entries.sql` — `url_entries` table with FK, constraints, and indexes per plan.md
- [ ] T010 Create migration `db/migrations/003_add_user_id_fk.sql` — adds `user_id` FK constraint to `lists` referencing NextAuth `users` table; **⚠ deferred migration**: this file must NOT be executed until after T020 (NextAuth adapter) has provisioned the `users` table; add a guard comment at the top: `-- DEFERRED: run after NextAuth adapter tables are created (see T020)`
- [ ] T011 Create a `db/migrate.ts` script that runs all `.sql` files in `db/migrations/` in order against `DATABASE_URL`; add `"db:migrate"` npm script and a `"db:migrate:base"` variant that runs only migrations 001–002 (safe before T020); document in the script that migration 003 requires the NextAuth `users` table to exist first
- [ ] T012 [P] Create `types/list.ts` — export `ListState`, `ListRow`, `List` interfaces per plan.md
- [ ] T013 [P] Create `types/url-entry.ts` — export `EnrichmentStatus`, `UrlEntryRow`, `UrlEntry` interfaces per plan.md
- [ ] T014 [P] Create `types/enrichment.ts` — export `EnrichmentResult` interface
- [ ] T015 [P] Create `lib/token.ts` — export `generateOwnerToken(): string` using `crypto.randomBytes(32).toString('hex')`
- [ ] T016 [P] Create `lib/enrich.ts` — export `fetchEnrichment(url: string): Promise<EnrichmentResult>` with 5 s `AbortController` timeout; `parseMetaTags` helper extracts `og:title`, `<title>`, `og:description`, `<meta name="description">`; returns `{ title: null, description: null }` on any failure
- [ ] T017 [P] Create `lib/slug.ts` — export `generateUniqueSlug(maxAttempts?: number): Promise<string>` (adjective-noun-4digit, 10-attempt retry calling `slugExists`); export `validateSlug(slug: string): { valid: boolean; reason?: string }` (regex, min 3, max 60, reserved word check per plan.md)
- [ ] T018 Create `db/queries/lists.ts` — implement all 8 query functions per plan.md using parameterized `$n` placeholders; import from `db/pool`; explicitly type all return values using `ListRow`
- [ ] T019 Create `db/queries/url-entries.ts` — implement all 5 query functions per plan.md; every mutating query scopes by `list_id` in addition to entry `id`; explicitly type return values using `UrlEntryRow`
- [ ] T020 Configure NextAuth.js: create `app/api/auth/[...nextauth]/route.ts`; add at least one OAuth provider (GitHub); set `session: { strategy: 'database' }` in the NextAuth config object; wire up the NextAuth database adapter using `DATABASE_URL`
- [ ] T021 Create root `app/layout.tsx` with `SessionProvider` wrapper for NextAuth, Tailwind base styles import, and global `<Toaster>` for shadcn/ui toast notifications
- [ ] T022 Create `app/globals.css` with Tailwind directives (`@tailwind base/components/utilities`) and any shadcn/ui CSS variable overrides

**Checkpoint**: `npm run db:migrate` succeeds against a local Postgres instance; all types compile with `tsc --noEmit`; NextAuth session endpoint responds at `/api/auth/session`.

---

## Phase 3: User Story 1 — Create a List and Add URLs (Priority: P1) 🎯 MVP

**Goal**: A creator can open the app, create a named list, add URLs (enriched with title + description), edit or delete individual entries, and delete the entire list — without publishing or sharing.

**Independent Test**: Open the app → click "Create new list" → enter name → add 3 URLs → verify each shows title/description → edit one URL → delete one URL → delete the entire list. All operations succeed; no publishing required.

- [ ] T023 [US1] Create `CreateListSchema` Zod schema and `createListAction` Server Action in `app/(marketing)/actions.ts` — generates `ownerToken`, inserts into `lists`, redirects to `/list/[token]`; define the schema in `actions.ts` (server-side file), not inside `CreateListForm.tsx`, to avoid bundling Zod into the client bundle; the form may import and re-export the schema for client-side pre-validation via a named export
- [ ] T024 [US1] Create client component `app/(marketing)/_components/CreateListForm.tsx` — shadcn/ui `Input` + `Button`; calls `createListAction` on submit; shows loading state; displays validation error inline
- [ ] T025 [US1] Create `app/(marketing)/page.tsx` — Server Component landing page; renders headline copy and `CreateListForm`; uses `(marketing)` route group layout
- [ ] T026 [US1] Create `app/(marketing)/layout.tsx` — minimal layout for the marketing group (no management chrome)
- [ ] T027 [US1] Create `app/(manage)/layout.tsx` — layout for the management route group (navigation chrome, session-aware header)
- [ ] T028 [US1] Create Zod schemas (`AddUrlSchema`, `UpdateUrlSchema`, `DeleteUrlSchema`, `DeleteListSchema`) and Server Actions `addUrlAction`, `updateUrlAction`, `deleteUrlAction`, `deleteListAction` in `app/(manage)/list/[token]/actions.ts` — each action validates input with Zod, verifies `owner_token` ownership, performs DB mutation, calls `touchList`, calls `revalidatePath(\`/list/${token}\`)` immediately after mutation (do not defer to T050) so the management Server Component reflects changes without a full reload, returns `{ success, data } | { success: false, error }` discriminated union; `addUrlAction` must compute `display_order` as `COALESCE(MAX(display_order), -1) + 1` from existing entries for the list before inserting the new row, ensuring correct sequential ordering
- [ ] T029 [US1] Wire `addUrlAction` to call `fetchEnrichment(url)` inline (awaited) after inserting the entry; update the entry with `setEnrichment`; handle enrichment failure gracefully (entry stays saved with `enrichment_status: 'failed'`)
- [ ] T030 [US1] Create client component `app/(manage)/list/[token]/_components/AddUrlForm.tsx` — shadcn/ui `Input` + `Button`; calls `addUrlAction(token, url)`; shows spinner during submission; displays inline error from action result
- [ ] T031 [US1] Create client component `app/(manage)/list/[token]/_components/UrlEntryRow.tsx` — displays URL entry title, description, and raw URL; renders a shadcn/ui `Badge` for `enrichment_status`; toggles between read mode and inline edit mode; edit mode shows `Input` fields for `url`, `title`, `description` with a save `Button` that calls `updateUrlAction`; delete `Button` calls `deleteUrlAction` with a shadcn/ui `AlertDialog` confirmation
- [ ] T032 [US1] Create client component `app/(manage)/list/[token]/_components/DeleteListButton.tsx` — shadcn/ui `AlertDialog` with confirm prompt; calls `deleteListAction(token)` on confirm; shows loading state
- [ ] T033 [US1] Create `app/(manage)/list/[token]/page.tsx` — Server Component; fetches list by token (`getListByToken`) — calls `notFound()` if missing; fetches entries (`getEntriesByListId`); renders list name, state `Badge`, `AddUrlForm`, array of `UrlEntryRow`, and `DeleteListButton`; passes `PublishDialog` placeholder (stubbed until Phase 4)
- [ ] T034 [US1] Create `app/(manage)/list/[token]/loading.tsx` — skeleton loading state for the management view using shadcn/ui skeleton primitives
- [ ] T035 [US1] Create `app/(manage)/list/[token]/error.tsx` — error boundary component showing a generic error message with retry option

**Checkpoint — US1**: Create a list, add 3 URLs with visible title/description enrichment, edit one, delete one, delete the list. No publish flow required. All CRUD operations reflect immediately without full-page reload.

---

## Phase 4: User Story 2 — Publish and Share a List (Priority: P2)

**Goal**: A creator can publish their list at a chosen or auto-generated slug, receive a shareable public URL, and copy it to clipboard. The management view shows a "Copy link" control once published.

**Independent Test**: Take a list with at least one URL → click Publish → accept auto-generated slug or enter "my-resources" → verify public URL `/{slug}` is displayed → click "Copy link" → verify clipboard contains correct URL → attempt to publish a second list with slug "my-resources" → verify conflict error is shown.

- [ ] T036 [US2] Add `PublishListSchema` Zod schema and `publishListAction` Server Action to `app/(manage)/list/[token]/actions.ts` — validates slug format, calls `validateSlug`, checks `slugExists`, verifies list has ≥1 entry, updates `state = 'published'` and `slug`, calls `revalidatePath(\`/list/${token}\`)` to refresh the management view and `revalidatePath(\`/${slug}\`)` to prime the public view cache, returns `{ publicUrl }`
- [ ] T037 [US2] Add `getSuggestedSlugAction` Server Action to `app/(manage)/list/[token]/actions.ts` — calls `generateUniqueSlug()` from `lib/slug.ts` and returns `{ slug: string }`; use a Server Action (not a Route Handler) to comply with Constitution II, which prohibits Client Components from calling internal API routes when a Server Action is viable
- [ ] T038 [US2] [P] Wire `getSuggestedSlugAction` into `PublishDialog` — on dialog open, invoke the action via `useTransition` (or `useState` + async call inside `useEffect`) and pre-fill the slug `Input` with the returned value; show a Lucide `Loader2` spinner while the action is pending; `app/api/suggest-slug/route.ts` is NOT created (removed — Server Action is the compliant approach)
- [ ] T039 [US2] Create client component `app/(manage)/list/[token]/_components/PublishDialog.tsx` — shadcn/ui `Dialog`; on open calls `getSuggestedSlugAction()` (Server Action, not a `fetch` call) to obtain a suggested slug; renders shadcn/ui `Input` pre-filled with suggestion; user can override; inline `validateSlug` feedback on change; "Publish" `Button` calls `publishListAction(token, slug)`; shows server-side conflict error inline if slug taken; on success shows the public URL and closes dialog
- [ ] T040 [US2] Create client component `app/(manage)/list/[token]/_components/CopyLinkButton.tsx` — shadcn/ui `Button`; uses `navigator.clipboard.writeText(url)` on click; toggles label to "Copied!" for 2 s with a shadcn/ui `Toast` confirmation
- [ ] T041 [US2] Update `app/(manage)/list/[token]/page.tsx` to replace the `PublishDialog` stub: render `PublishDialog` when `state === 'draft'`; render `CopyLinkButton` with the full public URL when `state === 'published'`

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

- [ ] T045 [P] Create `app/dashboard/page.tsx` — Server Component; reads NextAuth session (`getServerSession`); if no session redirects to `/`; calls `getListsByUserId(session.user.id)`; renders table/list of owned lists with list name, state badge, link to management view `/list/[token]`, and public URL if published
- [ ] T046 [P] Create `app/dashboard/loading.tsx` — skeleton loading state for the dashboard
- [ ] T047 [P] Create `app/not-found.tsx` — global 404 fallback page for any unmatched route
- [ ] T048 [P] Create `middleware.ts` — protect `/dashboard` routes; redirect to `/` if NextAuth session is absent; allow all other routes through
- [ ] T049 [P] Add `export const dynamic = 'force-dynamic'` to management page (`app/(manage)/list/[token]/page.tsx`) and dashboard page to prevent accidental static caching of user-specific data
- [ ] T050 Audit all Server Actions: ensure every action that mutates the DB calls `revalidatePath` or `revalidateTag` where appropriate so the management view re-renders updated data after mutations
- [ ] T051 [P] Add `export const metadata` to `app/(marketing)/page.tsx` with site title, description, and OG image defaults for social sharing previews of the landing page
- [ ] T052 [P] Update `app/(manage)/list/[token]/_components/UrlEntryRow.tsx` to show a "No preview available" indicator (muted text, link icon only) when `enrichment_status === 'failed'`, and a spinner/loading indicator when `enrichment_status === 'pending'`
- [ ] T053 Final integration pass: run `tsc --noEmit`; resolve all TypeScript errors; ensure no `any` types; verify no `components/ui/` files were manually edited; confirm no SQL string interpolation exists anywhere in `db/queries/`; manually verify the post-publish edit loop (FR-017): publish a list, add a new URL entry to the now-published list, confirm the public view at `/{slug}` reflects the new entry and the `last updated` timestamp has advanced — this path is easily missed in isolated per-story testing
- [ ] T054 [P] Address SC-003 (public page readable within 2 s): add `export const revalidate = 60` to `app/[slug]/page.tsx` for ISR caching; verify the public list page scores ≥90 Lighthouse Performance in a local production build (`next build && next start`); document caching strategy in a comment at the top of the page file

---

## Dependencies (Story Completion Order)

```
Phase 1 (Setup)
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
- T038 must complete after T037 (wiring the Server Action into the dialog requires the action to exist first)
- T036 and T037 must both complete before T039 (the dialog calls both `publishListAction` and `getSuggestedSlugAction`)

### Phase 6:
- T045–T052 are all independent and can run in parallel

---

## Implementation Strategy

### Suggested MVP Scope (Phase 1 + Phase 2 + Phase 3 only)

Deliver User Story 1 first. A creator can create a list, add/edit/delete URLs with enrichment, and delete the list. This is a fully functional private link organiser — demonstrable and testable without publishing or sharing. It validates the DB stack, Server Actions pattern, enrichment pipeline, and management UI.

| Phase | Stories Delivered | Independently Demonstrable? |
|-------|------------------|-----------------------------|
| 1 + 2 + 3 | US1 (Create & Manage) | ✅ Yes — private list creation and curation |
| + 4 | US2 (Publish & Share) | ✅ Yes — creator can share a link |
| + 5 | US3 (Public View) | ✅ Yes — full user journey end to end |
| + 6 | Polish + Dashboard | ✅ Yes — registered user experience |

---

## Task Count Summary

| Phase | Tasks | Parallelizable |
|-------|-------|----------------|
| Phase 1: Setup | 6 (T001–T006) | 3 |
| Phase 2: Foundational | 16 (T007–T022) | 10 |
| Phase 3: US1 | 13 (T023–T035) | 5 |
| Phase 4: US2 | 6 (T036–T041) | 2 |
| Phase 5: US3 | 3 (T042–T044) | 2 |
| Phase 6: Polish | 10 (T045–T054) | 8 |
| **Total** | **54** | **30 (56%)** |
