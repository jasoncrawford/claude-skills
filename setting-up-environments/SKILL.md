---
name: setting-up-environments
description: Use when starting a new project that needs a database or external service, when adding a test suite that touches shared state, or when production credentials need to be separated from development
---

# Setting Up Environments

## Overview

Every project needs at least three isolated environments: **test**, **dev**, and **production**. All differences between them live in environment variables. Environments are flat — no inheritance, no "dev extends base" — each is a complete, independent configuration.

## When to Use

- Starting a new project with a database or external service
- Adding automated tests that touch a database or API
- Deploying to production for the first time
- Noticing test data appearing in your dev database (too late — but fix it now)

## The Three Environments

| Environment | Purpose | Checked into git? | Where config lives |
|-------------|---------|-------------------|-------------------|
| **test** | Automated tests (CI + local) | Yes | `.env.test` |
| **dev** | Local development | Yes | `.env` |
| **production** | Live users | **Never** | Hosting platform (Vercel, Fly, etc.) |

### Why test and dev are checked in

Test and dev configs contain local/throwaway credentials (local database, test API keys). Checking them in means any developer can clone and run immediately — no setup doc to follow, no secrets to request. These credentials have no security value outside the developer's machine.

### Exception: test-only auth bypasses

A credential is only throwaway if no deployed code accepts it. A test-only admin/bearer token that skips per-user auth is a master key if the same code path is live in production, and committing its value publishes it. For such tokens:

- **Refuse the path in production** (e.g. `VERCEL_ENV === 'production'`). This is a security gate, not the behavioral branching warned against below.
- **Fail closed**: if the token is unset or short, treat bypass auth as disabled. Never build the expected value by interpolating an env var (`` `Bearer ${process.env.TOKEN}` `` matches `Bearer undefined`).
- **Compare in constant time** (`crypto.timingSafeEqual`, ideally on hashes so lengths match).
- **Don't commit the value**: have the test runner generate one per run (e.g. in `playwright.config.ts`, set `process.env.X ||= randomBytes(32)` so the dev servers and workers inherit it), and leave it out of `.env`/`.env.test`.

### Why production is never checked in

Production credentials grant access to real user data. They belong in your hosting platform's environment variable UI, not in any file on any developer's laptop. If your `.env` contains production database URLs, you have a security problem.

## Core Principles

### 1. Flat, not hierarchical

Each environment file is a complete, standalone configuration. No `.env.base` that others extend. No `dotenv-flow` or inheritance chains.

**Why:** Inheritance creates invisible coupling. When you change a "base" value, you may break an environment you weren't thinking about. Flat files are boring and repetitive — that's the point. You can read any single file and know exactly what that environment will use.

### 2. Isolation through data, not code

Environments run the same code. The only differences are environment variable values. Typically this means:
- Different database schemas, databases, or database instances
- Different API keys (test keys vs. live keys)
- Different service URLs (localhost vs. cloud)

**Never** use `if (process.env.NODE_ENV === 'test')` to change behavior. If test and production need different behavior, that's a feature flag — also controlled by an environment variable.

### 3. Local services for test and dev

Tests must hit local services — local database, local auth, local storage. No network calls to cloud services. Tests that depend on a remote database are slow, flaky, and break when the service has an outage or someone pauses the free tier.

Dev should also be local whenever practical. Most databases and queues have a local option (Postgres, Redis, Supabase CLI, LocalStack for AWS). Running locally means you can develop offline, you're not sharing state with other developers, and you're not paying for cloud resources during development.

**Cloud is for production.** If your dev environment points at a cloud database, every developer shares one instance — migrations collide, test data leaks between people, and an outage blocks the whole team. If your test environment points at a cloud database, your CI is one expired credit card away from failing.

When a service genuinely can't run locally (e.g., a third-party API with no emulator), use a dedicated test/sandbox account with throwaway credentials, and accept that those tests are integration tests — slower and less reliable by nature.

### 4. Test isolation is non-negotiable

Tests must never read or write the dev database. Common isolation strategies:

- **Separate schema** (e.g., Postgres `search_path`): Same database instance, different namespace. Cheapest option for local dev.
- **Separate database**: Different database name on the same server.
- **Separate instance**: Entirely different server. Most isolated but highest overhead.

Pick the lightest option that gives you full isolation. For most projects, a separate schema or database on localhost is sufficient.

#### Parallel test workers: scope your truncation

When a test runner executes test files in parallel (e.g., Vitest workers, Jest `--runInBand=false`), each file runs in its own process but all share the same database. A `beforeEach` that truncates **all** tables will delete rows that a concurrent file just inserted, causing intermittent failures that only appear under parallelism.

**Rule: each test file's `beforeEach` truncates only the tables that file owns.**

```typescript
// ❌ orders.test.ts — deletes events too, breaking events.test.ts running in parallel
beforeEach(async () => {
  await Promise.all([
    db.from("events").delete().gt("id", 0),
    db.from("notifications").delete().gt("id", 0),
    db.from("orders").delete().neq("id", ""),
    db.from("order_items").delete().neq("id", ""),
  ]);
});

// ✅ orders.test.ts — only touches the table this file uses
beforeEach(async () => {
  await db.from("orders").delete().neq("id", "");
});
```

A shared `truncateAllTables()` helper is fine for a global teardown that runs after the entire suite, but not for per-test `beforeEach` when files run in parallel.

#### Parallel checkouts: namespace schemas and ports per checkout

Several checkouts on one machine (for example, agents working in parallel) all share one local database server. If every checkout's tests use the same schema names and the same fixed server ports, one run's setup rebuilds the schemas partway through another's — with *its own branch's* migrations — and the failures look like real bugs (`relation "people" does not exist`, a constraint your migration changed).

- **Isolate by default; don't rely on settings.** Variables that someone (or an agent) has to remember get forgotten, and then every checkout shares the same schemas and ports. When nothing is set and not in CI, derive the namespace from a short hash of the checkout's path:
  - schema prefix: `test` + 6 hex digits of `sha256(repoRoot)` (e.g. `testa1b2c3`), giving `<prefix>_1..N` for worker schemas and `<prefix>` for the browser tests' schema;
  - ports: a pair picked from a range by the same hash (e.g. `4100 + 2 * (hash % 450)` for web, +1 for the API).
  Resolve the repo root from the module's own location (`path.resolve(import.meta.dirname, '..')`), not `process.cwd()`, so every process (test runner, workers, setup scripts, launched servers) derives the same value.
- **Keep fixed defaults in CI** (`CI` set: `test`, 3100/3101): one checkout per machine, and predictable names make CI logs easier to read.
- **Let explicit settings win**, in CI or not: e.g. `TEST_SCHEMA_PREFIX`, `E2E_WEB_PORT`, `E2E_API_PORT`. Specs should read the URL from one shared constant (or the runner's `baseURL`), never a literal `localhost:3100`.
- **Make port clashes fail loudly.** Two hashes can still land on the same ports. Start servers with a strict port (Vite `strictPort`, no `reuseExistingServer`), so a clash fails the run instead of silently sharing another checkout's server.
- **Scope destructive setup to your own namespace.** A "drop stale schemas" step must match only `^<prefix>_[0-9]+$`, and only the suite that owns those schemas should run it — not, say, the e2e setup, which would wipe a concurrent integration run's schemas.
- **Constrain the prefix so namespaces can't overlap or hit real schemas**: e.g. require `^test[a-z0-9]*$` — starting with `test` keeps it away from `public`/`auth`, and no underscore means one prefix's `_N` pattern never matches another prefix's schemas.
- **Give leftovers a cleanup command.** Each new checkout path (e.g. a fresh agent workspace) leaves its schemas behind. Provide a script that lists test schemas, marking the current checkout's, and can drop the others — documented as safe only when no other checkout is running tests, since it can't tell a leftover from a schema in use.

### 5. Loading the right config

Your test runner loads `.env.test`. Your dev server loads `.env`. Production reads from the hosting platform. Keep the loading mechanism simple and explicit.

```bash
# Test command loads .env.test explicitly
"test": "env-cmd -f .env.test playwright test"

# Dev server loads .env by default (most frameworks do this)
"dev": "vite"

# Production: hosting platform injects env vars — no file needed
```

**Watch out for tools that merge env files.** Some frameworks (e.g., Vercel CLI's `vercel dev`) auto-load `.env` and override `process.env`. If your test runner sets `DATABASE_SCHEMA=test` via `env-cmd` but your API server subprocess loads `.env` which doesn't set `DATABASE_SCHEMA`, the API server falls back to the default — and your test writes hit the dev database. Keep environment-specific variables out of `.env` if they need to differ between test and dev and your tooling merges aggressively.

**`env-cmd -f file` overrides variables already in the environment.** So `DB_SCHEMA=mine npm test` silently loses to a `DB_SCHEMA` in `.env.test`. For per-run settings, either keep them out of the env file entirely (read a separate variable like `TEST_SCHEMA_PREFIX` that the file never sets), or use `env-cmd --no-override -f .env.test` so the file only fills in what's unset — e.g. for servers a test runner launches with explicit `env`.

## Setting Up a New Project

1. **Create `.env`** with local dev credentials (localhost URLs, local DB, dev API keys)
2. **Create `.env.test`** with test credentials (same localhost, but different schema/database + test-specific values)
3. **Add `.env.local` and `.env.production` to `.gitignore`** — these are for local overrides and must never be committed
4. **Configure your hosting platform** with production env vars (never create a `.env.production` file)
5. **Update test scripts** to explicitly load `.env.test` (e.g., `env-cmd -f .env.test`)
6. **Verify isolation** — run tests, then check your dev database. If test data leaked, your isolation is broken.

## Preview Environments (Per-PR Branches)

Some stacks support automatic per-PR preview environments with isolated databases. For example, Supabase Branching creates a dedicated database instance for each Git branch, paired with Vercel's preview deploys.

This gives you a fourth environment type:

| Environment | Purpose | Checked into git? | Where config lives |
|-------------|---------|-------------------|-------------------|
| **preview** | Per-PR testing with isolated data | Yes (seed file) | Managed by platform (auto-provisioned) |

Preview environments are seeded from a seed file (e.g., `supabase/seed.sql`) that creates test users and sample data. The seed runs once on branch creation — not on every push. To re-seed, reset the branch from the platform dashboard.

**Critical:** Preview database provisioning and production migration deployment are separate settings. Just because preview branches get their own databases with migrations applied does **not** mean production receives those migrations on merge. With Supabase Branching, you must explicitly enable **"Deploy to production"** in the GitHub integration settings — otherwise migrations only apply to branch databases and the production schema silently drifts behind, causing queries to fail on missing columns/tables.

**Key principle:** Preview environments follow the same isolation rules as test — they get their own database instance with throwaway data, never sharing state with dev or production.

For Supabase-specific setup details (GitHub integration config, seed file format, gotchas), see the **vercel-supabase-stack** skill.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Production credentials in `.env` | Move to hosting platform. `.env` is for local dev only. |
| `.env.test` not checked in | Check it in. Test credentials are local/throwaway. |
| Test and dev share a database schema | Add a `DATABASE_SCHEMA` or equivalent env var. Use a separate schema for tests. |
| `if (NODE_ENV === 'test')` in application code | Remove it. Use an environment variable for the behavioral difference. |
| `.env.local` checked into git | Add to `.gitignore`. Local overrides are personal. |
| Environment inheritance (`dotenv-flow`, `.env.base`) | Replace with flat, standalone files. Repetition is fine. |
| Tests pointing at a cloud database | Run the database locally. Cloud = slow, flaky, shared state. |
| `beforeEach` truncates all tables across parallel test files | Each file truncates only its own tables — shared truncation causes concurrent files to lose data. |
| Dev pointing at a shared cloud database | Run locally. Use Supabase CLI, Docker Compose, etc. Cloud is for production. |
| Tool auto-loading `.env` clobbers test config | Keep differing variables out of `.env`, or use explicit loading that doesn't merge. |
| Fixed test schema names and ports shared by every checkout | Derive a schema prefix and ports from the checkout's path by default (fixed in CI, overridable by env); scope stale-schema drops to your own prefix. |
| Per-checkout isolation that only works if someone sets variables | Make the isolated values the default; parallel agents will forget. |
| Test-only admin/bypass token committed and accepted in production | Refuse it in production, fail closed when unset, generate it per test run. See "Exception: test-only auth bypasses". |
| `FOO=x npm test` ignored because `.env.test` sets `FOO` | `env-cmd` overrides by default: keep per-run settings out of the file, or use `--no-override`. |

## Checklist

- [ ] `.env` exists with local dev credentials (checked in)
- [ ] `.env.test` exists with test credentials (checked in)
- [ ] `.env.local` gitignored (for personal overrides)
- [ ] No `.env.production` file exists anywhere
- [ ] Production env vars set in hosting platform
- [ ] Test scripts explicitly load `.env.test`
- [ ] Test and dev databases/schemas are isolated
- [ ] Test and dev services run locally (no cloud dependencies)
- [ ] Any test-only auth bypass is refused in production, fails closed when unset, and its token is generated rather than committed
- [ ] No `if (NODE_ENV === ...)` branching in application code
- [ ] Running tests leaves dev database unchanged
- [ ] Two checkouts can run the full test suite at once with nothing set (distinct schemas and ports by default)
