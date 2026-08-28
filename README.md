# Smart Classroom

Production repository for Smart Classroom, governed by
[`docs/Smart_Classroom_Master_Spec_v3.0.md`](docs/Smart_Classroom_Master_Spec_v3.0.md).

## Task 0.1 scope

This foundation provides:

- npm workspaces and Git-ready repository configuration
- React + TypeScript + Vite application shell
- installable PWA manifest and service-worker build pipeline
- Supabase browser-client boundary and local Supabase CLI structure
- IndexedDB/Dexie and Sync Engine module boundaries
- Vitest, Testing Library, ESLint, Prettier, TypeScript and CI gates

It intentionally does **not** implement database tables, RLS policies, authentication,
domain features, demo data, or production credentials. Those require later approved tasks.

## Prerequisites

- Node.js 22.12 or newer
- npm 11 or newer
- Docker-compatible runtime only when running Supabase locally

## Setup

```bash
npm ci
cp .env.example .env.development.local
npm run dev
```

Replace the placeholders in the untracked environment file with the public URL and
publishable key for the **development** Supabase project. Never use a production
database for automated development tests, and never expose a service-role key to the
browser.

## Quality gates

```bash
npm run check
```

The CI workflow runs formatting, lint, strict type-checking, unit tests and the
production PWA build.

## Repository map

- `apps/web` — React PWA client
- `supabase` — versioned SQL migrations and Edge Functions
- `docs` — SSOT and implementation documentation
- `scripts` — repository automation

