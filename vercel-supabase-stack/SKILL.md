---
name: vercel-supabase-stack
description: Use when starting a new project and choosing a hosting and database stack, when setting up Vercel serverless functions with Supabase, when setting up production deploys or applying migrations on merge (before writing any deploy or migrate workflow), or when debugging issues with Vercel dev, Supabase CLI, or the interaction between them
---

# Vercel + Supabase Stack

## Overview

Vercel for hosting (static frontend + serverless API functions) and Supabase for database (Postgres + realtime subscriptions). Zero infrastructure to manage, generous free tiers, local development with full parity. Good default choice for small-to-medium web apps with a database.

## When to Choose This Stack

**Good fit:**
- SPA or SSR frontend with a handful of API endpoints
- Postgres is the right database (relational data, JSONB, full-text search)
- You want realtime subscriptions (Supabase has this built in)
- You want to go from zero to deployed in an afternoon
- Team of 1-5 people, no dedicated ops

**Poor fit:**
- Long-running server processes (Vercel functions have a 10s/60s timeout)
- WebSocket server you control (Vercel doesn't support persistent connections — Supabase Realtime is the workaround)
- High-volume writes that need connection pooling tuning (Supabase free tier has limits)
- You need a non-Postgres database
- Complex backend with background jobs, queues, cron (you'll outgrow serverless quickly)

**When to look elsewhere:**
- Fly.io or Railway if you need a long-running server
- Cloudflare Workers + D1/Turso if you want edge-first with SQLite
- AWS/GCP if you need full infrastructure control

## How the Pieces Fit Together

```
┌──────────────────────────────────────────────┐
│  Vercel                                      │
│  ┌────────────────┐  ┌────────────────────┐  │
│  │  Static files   │  │  /api/* functions   │  │
│  │  (Vite build)   │  │  (Node.js)         │  │
│  └────────────────┘  └────────┬───────────┘  │
└───────────────────────────────┼───────────────┘
                                │ service key
                                ▼
                    ┌───────────────────────┐
                    │  Supabase             │
                    │  Postgres + Realtime  │
                    └───────────────────────┘
                                ▲
                                │ anon key (RLS)
                    ┌───────────────────────┐
                    │  Browser client       │
                    │  (for realtime only)  │
                    └───────────────────────┘
```

**Two Supabase keys, two purposes:**
- **Service key** — used by API functions on the server. Bypasses Row Level Security. Never exposed to the browser.
- **Anon key** — used by the browser client for realtime subscriptions. Subject to RLS. Safe to expose (it's in the JS bundle).

## Project Structure

```
project/
├── index.html
├── src/                    # Frontend (Vite)
├── api/                    # Vercel serverless functions
│   ├── events/index.ts     # Each folder = one endpoint
│   ├── state/index.ts
│   └── tsconfig.json       # SEPARATE tsconfig (CommonJS)
├── lib/                    # Shared server utilities
│   ├── supabase.ts         # Supabase client singleton
│   └── auth.ts
├── supabase/
│   ├── config.toml         # Local Supabase configuration
│   └── migrations/         # SQL migration files
├── vercel.json
├── vite.config.js
├── tsconfig.json           # Frontend tsconfig (ESNext)
├── .env                    # Local dev credentials
└── .env.test               # Test credentials
```

## Critical Setup Details

### Two tsconfigs

The root `tsconfig.json` uses ESNext modules (for Vite/browser). Vercel serverless functions need CommonJS. Without a separate `api/tsconfig.json`, your functions will crash in production with module format errors.

```jsonc
// api/tsconfig.json
{
  "compilerOptions": {
    "module": "CommonJS",
    "moduleResolution": "node",
    "target": "ES2020",
    "esModuleInterop": true
  },
  "include": ["./**/*.ts", "../lib/**/*.ts"]
}
```

The `include` path pulls in shared `lib/` utilities so both frontend and API can import from the same helpers.

### vercel.json routing

```json
{
  "framework": "vite",
  "routes": [
    { "src": "/api/(.*)", "dest": "/api/$1" },
    { "handle": "filesystem" }
  ]
}
```

This routes `/api/*` to serverless functions and everything else to the Vite build output.

### Local dev: two servers

Vite serves the frontend. `vercel dev` runs the API functions locally. Vite proxies `/api/*` to the Vercel dev server so the browser sees a single origin.

```jsonc
// package.json scripts
"dev": "vite",                              // Frontend on :3000
"dev:api": "vercel dev --listen 3001 --yes", // API on :3001
```

```javascript
// vite.config.js — proxy API calls to vercel dev
server: {
  port: 3000,
  proxy: {
    '/api': { target: 'http://localhost:3001', changeOrigin: true }
  }
}
```

Run both in separate terminals during development. The frontend works without the API server (for offline-first apps, the API is optional during dev).

### Supabase CLI for local database

```bash
supabase init          # Creates supabase/ directory
supabase start         # Starts local Postgres, Realtime, Auth, Studio
supabase db reset      # Reapply all migrations from scratch
supabase link <ref>            # Set the checkout's default cloud project (optional)
supabase db push --remote      # Apply migrations to the linked project (or --remote=<ref>)
```

**Supabase CLI v3 changed the default target.** `db push`, `gen types`, `migration list` and similar commands now act on the **local stack** unless you pass `--remote` (the linked project) or `--remote=<ref|branch|url>`. The v2 flags `--local`, `--linked`, `--project-ref` and `--db-url` are deprecated (removed in v4); drop `--local` and use `--remote` instead of the others. Scripts and CI that ran a bare `supabase db push` under v2 will silently try `127.0.0.1:54322` under v3. Workflows that install the CLI with `version: latest` pick this up without warning.

Local Supabase defaults to `http://127.0.0.1:54321` (ports 54320–54329). Credentials are deterministic (same for everyone) — safe to check into `.env`.

**Give each project its own port block.** The defaults collide as soon as a second local Supabase project is running (`Bind for 0.0.0.0:54322 failed: port is already allocated`), which blocks `supabase start` and every live-DB test. At setup, change every `port`/`shadow_port` in `supabase/config.toml` to an unused block (e.g. 544xx: API 54421, DB 54422, shadow 54420, pooler 54429, Studio 54423, mail 54424, analytics 54427). Check what's taken with `docker ps --format '{{.Names}} {{.Ports}}'`. Point `SUPABASE_URL` in `.env`, `.env.test`, `.env.example` and any test fallback URL at the new API port, and add a unit test that parses `config.toml` and asserts the env files match, so they can't drift.

**Let `.env.test` win over inherited env vars in the test runner.** If the Playwright config fills `process.env` from `.env.test` only when a var is unset, a `SUPABASE_URL` exported by another project's shell (or an agent harness) points test files at a different database than the `env-cmd -f .env.test` web servers, which do override. Assign unconditionally so both sides agree.

### Supabase client singleton (server-side)

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';

let _supabase = null;

export function getSupabase() {
  if (_supabase) return _supabase;
  const schema = process.env.SUPABASE_SCHEMA || 'public';
  _supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_SERVICE_KEY, {
    db: { schema }
  });
  return _supabase;
}
```

The `schema` parameter enables test isolation — test env sets `SUPABASE_SCHEMA=test`, dev uses the default `public`.

### Test isolation via Postgres schemas

Create a `test` schema that mirrors your `public` schema tables. Tests use `SUPABASE_SCHEMA=test` so they hit `test.events` instead of `public.events`. Same database instance, fully isolated data.

```sql
-- migration: create test schema
CREATE SCHEMA test;
CREATE TABLE test.events ( /* same columns as public.events */ );
GRANT USAGE ON SCHEMA test TO anon, authenticated, service_role;
GRANT ALL ON ALL TABLES IN SCHEMA test TO anon, authenticated, service_role;
```

Don't forget to expose the `test` schema in `supabase/config.toml`:
```toml
[api]
schemas = ["public", "graphql_public", "test"]
```

### Environment variables for production

Set these in the Vercel dashboard (Settings > Environment Variables), never in a file:

- `SUPABASE_URL` — your cloud project URL (`https://xxxx.supabase.co`)
- `SUPABASE_ANON_KEY` — public key for browser client
- `SUPABASE_SERVICE_KEY` — secret key for API functions
- Any app-specific secrets (API tokens, etc.)

**Gotcha:** When using `vercel env add` via CLI, pipe with `printf` not `echo` — `echo` adds a trailing newline that becomes part of the value.

### Vite `define` for frontend config

Inject build-time config into the frontend bundle:

```javascript
// vite.config.js
define: {
  __SUPABASE_URL__: JSON.stringify(process.env.SUPABASE_URL || ''),
  __SUPABASE_ANON_KEY__: JSON.stringify(process.env.SUPABASE_ANON_KEY || ''),
}
```

These become global constants replaced at build time. The frontend never reads `process.env` directly.

## Production Deploys: Use the Two Integrations

Let each platform's GitHub integration deploy `main`. Don't write your own deploy workflow.

- **Vercel's Git integration** builds and deploys `main` to production, and builds a preview for each PR. Leave `git.deploymentEnabled` out of `vercel.json`. Setting `"main": false` turns production deploys off.
- **Supabase's GitHub integration** applies new files in `supabase/migrations` to the production database on each merge to `main`. **It's available on every plan, free included, and doesn't need Branching.** Set it up in the Supabase project under **Integrations > GitHub**: connect the repo, set the working directory to `.` (see below), set the production branch to `main`, and turn **"Deploy to production"** on.

Neither one needs a credential in the repo or in CI. Don't replace them with a GitHub Actions workflow that runs `supabase db push` and `vercel deploy`. That needs `SUPABASE_ACCESS_TOKEN` and `VERCEL_TOKEN` as secrets (CLI v2 also needed `SUPABASE_DB_PASSWORD`; v3 creates a temporary login role from the access token). If any secret is missing, nothing deploys. One project did exactly this: production silently stopped updating for three merges, and the fix was to go back to the integrations.

**What the Supabase integration pushes to production:** migrations, plus any edge functions and storage buckets declared in `config.toml`. It doesn't push `config.toml`'s auth, API or other settings, or run the seed, unless a `[remotes.<name>]` section names the production project ID. Keep `config.toml` free of `[remotes]` unless you mean to manage production's config from the file. Otherwise local values like `site_url = "http://localhost:3000"` could reach production. A test that reads `config.toml` and fails on `^\[remotes` is a cheap guard.

**Ordering:** the two integrations run side by side after a merge, so new code can go live a minute before its migration, or after. Write migrations the old code can live with (add columns and tables; drop or rename only in a later change). When new code needs a new column or table, merge the migration in its own PR first.

Supabase recommends making its check required in GitHub branch protection, so a PR can't merge when its migrations fail to apply.

## Supabase Branching (Preview Environments)

Supabase Branching creates an isolated database for each PR branch, paired with Vercel's preview deploys. Each preview gets its own Supabase instance with migrations applied and seed data loaded.

### GitHub Integration Setup

The same integration as in production deploys above. Branching only adds preview databases. In the Supabase dashboard under **Project Settings > Integrations > GitHub**:

- **Supabase directory** must be set to `.` (the repo root), NOT `supabase`. The setting means "the directory that *contains* your `supabase/` folder." Setting it to `supabase` causes path doubling — the system looks for `supabase/supabase/seed.sql` instead of `supabase/seed.sql`.
- **"Deploy to production"** must be **ON** ("Deploy changes to production on push including PR merges"). Without this, migrations only apply to branch databases — the production database never receives new migrations when PRs merge. This caused a production outage: a new column was never added to production, queries referencing it silently returned null, and the page appeared empty despite data existing.
- Enable **Automatic branching** to create Supabase branches for each Git branch.

### Seed File for Preview Data

Create `supabase/seed.sql` to populate preview branches with test data. This runs automatically when a branch database is created or reset.

**Key requirements for seeding auth users:**

```sql
-- Use extensions-qualified functions — pgcrypto is not in the default search_path
INSERT INTO auth.users (
  id, instance_id, aud, role, email, encrypted_password,
  email_confirmed_at, last_sign_in_at,
  raw_app_meta_data, raw_user_meta_data,
  created_at, updated_at,
  confirmation_token, email_change, email_change_token_new, recovery_token
) VALUES (
  'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  '00000000-0000-0000-0000-000000000000',
  'authenticated', 'authenticated',
  'test@example.com',
  extensions.crypt('test00', extensions.gen_salt('bf')),  -- NOT crypt(), must qualify
  now(), now(),
  '{"provider": "email", "providers": ["email"]}', '{}',
  now(), now(), '', '', '', ''
);

-- auth.identities row is REQUIRED for login to work
INSERT INTO auth.identities (
  id, user_id, identity_data, provider, provider_id,
  last_sign_in_at, created_at, updated_at
) VALUES (
  'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  '{"sub": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "email": "test@example.com"}',
  'email', 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  now(), now(), now()
);
```

**Critical rules:**
- Use `extensions.crypt()` and `extensions.gen_salt()` — the `pgcrypto` extension exists but isn't in the search path during seeding.
- Use plain INSERTs, NOT `DO $$` blocks — errors inside `DO` blocks are swallowed silently.
- Both `auth.users` and `auth.identities` rows are required — without the identity row, login fails silently.
- Include `confirmation_token`, `email_change`, `email_change_token_new`, `recovery_token` as empty strings.

### config.toml Compatibility

The branching CLI may not support all config keys that `supabase init` generates. Known unsupported keys:
- `health_timeout` under `[db]` — remove it (only needed for local Docker startup).

If you see `failed to parse config: 'db' has invalid keys:`, remove the offending key.

### Branching Behavior

- **Seed runs once** on branch creation or reset — not on every push. To re-seed, reset the branch from the Supabase dashboard.
- **Config changes** are compared against the deployed state. "Remote DB config is up to date" means no diff, not that it re-read the config.
- `sql_paths` in `[db.seed]` is ignored by the branching system — it uses a hardcoded default path. Keep `sql_paths = ["./seed.sql"]` for local `supabase db reset` compatibility.

## Gotchas

| Issue | Cause | Fix |
|-------|-------|-----|
| API functions crash with module errors in production | Root tsconfig uses ESNext, Vercel needs CommonJS | Add `api/tsconfig.json` with `"module": "CommonJS"` |
| `vercel dev` overrides env vars from `.env` | Vercel CLI auto-loads `.env` into process.env for serverless functions | Don't put environment-differentiating vars (like `SUPABASE_SCHEMA`) in `.env` — only put them in `.env.test` |
| Test data shows up in dev database | Test and dev share the same Postgres schema | Use `SUPABASE_SCHEMA=test` with a separate schema |
| `supabase start` fails | Docker not running, or port conflict | Start Docker Desktop; if "port is already allocated", another local Supabase project is on the same ports. Give this project its own port block in `config.toml` (see "Supabase CLI for local database") |
| Realtime not working locally | Table not added to realtime publication | Add `ALTER PUBLICATION supabase_realtime ADD TABLE your_table;` to migration |
| Deploy works but API returns 500 | Missing env vars in Vercel dashboard | Check all required vars are set for the Production environment |
| Supabase project pauses on free tier | No activity for 7 days | Visit the dashboard to unpause; set a reminder if tests depend on cloud |
| `supabase db push` fails with `unknown flag: --project-ref` | The `--project-ref` flag was removed from newer CLI versions | Use `supabase db push --remote=<ref>` (CLI v3) |
| `supabase db push` in CI fails with `connect ECONNREFUSED 127.0.0.1:54322` | CLI v3 targets the local stack by default; v2 targeted the linked project | `supabase db push --remote="$REF" --yes` with `SUPABASE_ACCESS_TOKEN` set. `--yes` (or `SUPABASE_YES=1` in the shell) is required: v3 refuses hosted changes in non-interactive runs without it. No `supabase link` step or DB password needed. Verify with `--dry-run`, which is read-only |
| `supabase db push` fails with "IPv6 is not supported on your current network" | The network (e.g. a CI runner) has no IPv6, and the CLI couldn't look up the IPv4 pooler | Make sure `SUPABASE_ACCESS_TOKEN` is valid: with it, CLI v3's `--remote=<ref>` resolves the pooler via the Management API without a link. On CLI v2, run `supabase link --project-ref $REF` first. Better for CI: use the GitHub integration and don't push from CI at all |
| Merges stop reaching production after adding a deploy workflow | A hand-rolled workflow turned off Vercel's `main` deploys (`git.deploymentEnabled.main: false`) and needs secrets that aren't set | Delete the workflow, remove that `vercel.json` setting, and connect Supabase's GitHub integration with "Deploy to production" on (any plan) |
| Branching seed file not found (`supabase/supabase/seed.sql`) | GitHub integration "Supabase directory" set to `supabase` instead of `.` | Change to `.` in Project Settings > Integrations > GitHub |
| Branching config parse error (`invalid keys`) | `health_timeout` or other newer config keys not supported by branching CLI | Remove the unsupported key from `config.toml` |
| Seed runs but login fails silently | `crypt()`/`gen_salt()` not in search path, or `DO $$` block swallowing errors | Use `extensions.crypt()`, plain INSERTs, and include `auth.identities` row |
| Seed data not updating after push | Seed only runs on branch creation/reset | Reset the branch from Supabase dashboard |
| Sites/data visible on preview but missing in production | "Deploy to production" is OFF in GitHub integration — migrations never applied to production DB | Enable "Deploy to production" in Project Settings > Integrations > GitHub, then push to main to trigger |

## Deployment Checklist

- [ ] Vercel project created and linked to git repo
- [ ] All env vars set in Vercel dashboard (production)
- [ ] `api/tsconfig.json` with CommonJS module format
- [ ] `vercel.json` with API routing
- [ ] Supabase cloud project created and linked (`supabase link`)
- [ ] Initial migrations pushed to cloud once (`supabase db push` from a laptop). After that, the GitHub integration applies them
- [ ] Realtime enabled for tables that need subscriptions
- [ ] Test schema created (if using schema-based test isolation)
- [ ] Vercel deploys `main` through its Git integration (no `git.deploymentEnabled.main: false` in `vercel.json`)
- [ ] Supabase GitHub integration connected, with "Deploy to production" on and production branch `main` (any plan; not Branching-only)
- [ ] Supabase GitHub integration working directory set to `.`
- [ ] `config.toml` has no `[remotes]` section unless production's config is meant to come from it
- [ ] No hand-rolled deploy or migrate workflow, and no deploy credentials in CI secrets
- [ ] Supabase Branching: `seed.sql` uses `extensions.crypt()` and plain INSERTs
- [ ] Supabase Branching: `config.toml` has no unsupported keys (e.g., `health_timeout`)
