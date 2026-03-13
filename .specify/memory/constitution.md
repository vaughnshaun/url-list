<!-- SYNC IMPACT REPORT
Version change: 1.0.0 → 1.1.0
Bump rationale: MINOR — new Branch & Version Control section added under Quality Gates; direct-to-main commits added to Prohibited Patterns.
Modified principles: None renamed.
Added sections: Quality Gates › Branch & Version Control
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md — ✅ no constitution-check references affected
  - .specify/templates/spec-template.md — ✅ no scope constraints affected
  - .specify/templates/tasks-template.md — ✅ no task categorization affected
Follow-up TODOs: None
-->

# URL List Constitution

## Core Principles

### I. Next.js App Router First (NON-NEGOTIABLE)
All routing, data fetching, and rendering must use the Next.js App Router exclusively. Pages Router is prohibited. Server Components are the default; Client Components (`"use client"`) are used only when browser APIs, interactivity, or React hooks require them. Data fetching happens in Server Components via `async/await` — no `useEffect` for initial data loading. Route handlers (`app/api/`) are used only for non-page API endpoints.

### II. Server-Side Data Access Only (NON-NEGOTIABLE)
Database queries run exclusively in Server Components, Server Actions, or Route Handlers — never in Client Components. No database credentials, query logic, or connection strings are ever exposed to the client bundle. All mutations use Next.js Server Actions; direct `fetch` calls to internal API routes from Client Components are prohibited when a Server Action can be used instead.

### III. shadcn/ui as the Exclusive Component Foundation (NON-NEGOTIABLE)
All UI is built from shadcn/ui primitives. No third-party component libraries (Material UI, Chakra, Ant Design, etc.) may be introduced. Custom components must be composed from shadcn/ui primitives and Radix UI. Direct DOM manipulation or non-Tailwind inline styles are prohibited. The `components/ui/` directory is owned exclusively by shadcn/ui — do not manually edit generated files there.

### IV. Postgres via Parameterized Queries Only (NON-NEGOTIABLE)
All database interactions use the standard `pg` (node-postgres) driver with parameterized queries. ORMs and query builders (e.g., Prisma, Drizzle, Kysely) are prohibited. Raw string interpolation in SQL is strictly prohibited. Schema changes are managed through versioned migration files — no ad-hoc `ALTER TABLE` statements outside of migrations. Transactions are used for any multi-step write operations. Connection pooling is required; creating new connections per request is prohibited.

### V. Type Safety End-to-End (NON-NEGOTIABLE)
TypeScript strict mode is always enabled (`strict: true`). No `any` types — use `unknown` and narrow appropriately. Database query return types must be explicitly typed or inferred from a schema definition. All Server Actions and Route Handlers validate input with a schema library (e.g., Zod) before processing. Shared types live in a central `types/` directory and are imported, never redeclared.

### VI. Simplicity and Colocation
Code lives as close as possible to where it is used. Feature-specific components, hooks, and utilities are colocated with their route segment. Shared abstractions are introduced only when the same logic is needed in three or more places (Rule of Three). Premature abstraction is treated as technical debt. Dependencies are added deliberately — every new package requires justification.

## Technology Standards

### Mandatory Stack
- **Framework**: Next.js (App Router) — latest stable version
- **UI Components**: shadcn/ui + Radix UI primitives
- **Styling**: Tailwind CSS only — no CSS Modules, Styled Components, or Emotion
- **Database**: PostgreSQL — accessed via the standard `pg` (node-postgres) driver with parameterized queries; no ORM or query builder
- **Language**: TypeScript with strict mode enabled

### Prohibited Patterns
- Pages Router (`pages/` directory)
- Client-side database access
- `useEffect` for data fetching
- Unparameterized SQL queries
- `any` type annotations
- Non-Tailwind styling methods
- Manually editing files in `components/ui/`
- Direct commits to `main` (all changes MUST go through a feature branch and pull request)

## Quality Gates

### Before Every PR
- All TypeScript errors are resolved — no `// @ts-ignore` suppressions without documented justification
- No raw SQL string interpolation introduced
- Client Components added with documented reason for why a Server Component was insufficient
- New dependencies documented with rationale

### Branch & Version Control
- All work MUST be done on a dedicated feature branch; direct commits to `main` are strictly prohibited.
- Branch names MUST follow the pattern `{type}/{short-description}` (e.g., `feat/url-import`, `fix/auth-redirect`, `chore/update-deps`).
- Every branch MUST be merged into `main` via a pull request — no force-pushes to `main`.
- Pull requests require at least one passing CI check and one reviewer approval before merge.
- Feature branches MUST be deleted after a successful merge.

### Schema & Migration Rules
- Every schema change has a corresponding migration file
- Migrations are tested locally before merging
- Breaking schema changes include a rollback migration

## Governance

This constitution supersedes all other development practices and coding conventions. Exceptions require explicit documented justification and team approval. All code reviews must verify compliance with these principles before merge.

**Version**: 1.1.0 | **Ratified**: 2026-03-12 | **Last Amended**: 2026-03-13
