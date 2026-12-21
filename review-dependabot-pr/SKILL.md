---
name: review-dependabot-pr
description: Use when a Dependabot PR is open and needs a merge decision or has failing CI checks
---

# Reviewing Dependabot PRs

## Overview

Patch and minor bumps auto-merge via the `dependabot-automerge.yml` workflow when CI passes. This skill covers the cases that need active review: **major version bumps** and **failing CI**.

## Decision Flowchart

```dot
digraph review {
  "What kind of update?" [shape=diamond];
  "CI passing?" [shape=diamond];
  "Package scrutiny level?" [shape=diamond];
  "Re-run workflow" [shape=box];
  "Fix breaking change" [shape=box];
  "Defer/close: complex fix" [shape=box];
  "Merge" [shape=box];
  "Read changelog" [shape=box];
  "Request user UAT" [shape=box];

  "What kind of update?" -> "CI passing?" [label="patch/minor"];
  "What kind of update?" -> "Package scrutiny level?" [label="major"];
  "CI passing?" -> "Enable auto-merge if not set" [label="yes"];
  "CI passing?" -> "Re-run workflow" [label="transient failure?"];
  "CI passing?" -> "Fix breaking change" [label="breaking change"];
  "Fix breaking change" -> "Comment and leave open" [label="too complex"];
  "Package scrutiny level?" -> "Read changelog" [label="medium/high"];
  "Package scrutiny level?" -> "Merge" [label="low — CI passes"];
  "Read changelog" -> "Merge" [label="no breaking changes for our usage"];
  "Read changelog" -> "Request user UAT" [label="high scrutiny or uncertain"];
}
```

## Package Scrutiny Levels

**Low — merge after CI passes, no changelog needed:**
- `@types/*` — TypeScript definitions only, no runtime behavior
- GitHub Actions (`actions/checkout`, `actions/setup-node`, etc.)
- Pure dev tooling with minimal direct API surface (vitest, eslint, prettier, typescript)

**Medium — skim the changelog, check for breaking changes in your usage:**
- Runtime deps with small API surface you call directly (dotenv, tsx, env-cmd)
- Build tools that affect output (vite, tailwind)
- Utility libraries (octokit, resend, playwright)

**High — read migration guide carefully, consider user UAT:**
- Framework majors (Next.js, React)
- Data/auth layer (Supabase client, `@supabase/ssr`)
- Anything in the critical path of the app's core feature

## Reading the Changelog

Search for: **removed**, **breaking**, **migration**, **deprecated**, **no longer**

Specifically check:
- Were APIs you're calling removed or renamed?
- Did defaults change in a way that affects behavior?
- Did peer dependency requirements change (e.g. now requires Node 22+)?
- Is there a migration guide? If so, read it.

If the changelog mentions none of your usage patterns → safe to merge.

If uncertain → request user UAT (see below).

## Fixing Failing CI on a Dependabot Branch

First, check if it's a transient failure — re-run the job. If it's real:

```bash
# Check out the Dependabot branch
git fetch origin
git checkout dependabot/npm_and_yarn/package-name-X.Y.Z

# Read the failure, make the fix
# ... edit files ...

git add <files>
git commit -m "fix: update usage for package-name vX breaking change"
git push
```

CI will re-run. If it passes, the PR can be merged.

**If the fix is non-trivial** (requires understanding business logic, affects tests, or touches core features), don't guess. Leave a comment on the PR explaining what broke and why it needs human attention, and leave the PR open. Don't close it — Dependabot will just recreate it noisily, and leaving it open keeps it visible for the human to act on.

Note: Dependabot may overwrite your branch if it rebases. If that happens, your commits disappear — you may need to re-apply the fix or ask the user to handle it.

### A pile of stuck Dependabot PRs usually means the gate is broken, not that each PR needs review

If you see many patch/minor Dependabot PRs sitting open for weeks despite the auto-merge workflow, don't review them one by one first. Auto-merge only *completes* once every required check passes — so if one required check is broken for everyone (e.g. a pinned CI tool version that stopped supporting the current `ubuntu-latest` runner image), none of these PRs can land regardless of their own content. Check whether a required check has been failing across unrelated PRs before assuming each stuck PR has its own problem. Fix the shared gate once, then let the backlog re-run and auto-merge on its own.

### Dependabot's lockfile drops native bindings of peer-only packages

If every npm Dependabot PR fails with "Cannot find native binding" / "Cannot find module '@rolldown/binding-…'" (or `@rollup/rollup-*`, `lightningcss-*`, `@esbuild/*`), diff the PR's `package-lock.json` against main. If it deletes platform-specific packages, check which entries carry both `"peer": true` and `"optional": true` on main. Dependabot drops exactly those when it regenerates the lockfile, even though local `npm install --package-lock-only` keeps them. The usual cause is a tool such as `vite` that is installed only to satisfy another package's peer dependency (e.g. vitest's).

Fix it on main, not on each PR: add the peer-installed parent as a direct devDependency, pinned to the version already locked. That clears the `peer` flags. Add a test that fails if any lockfile entry is both `peer` and `optional`. Then comment `@dependabot rebase` on the stuck PRs so they regenerate.

## Merging

Once satisfied the PR is safe:

```bash
gh pr merge <number> --repo jasoncrawford/<repo> --merge
```

Always use `--merge` (merge commit), not `--squash` or `--rebase`. This matches the repo's branch discipline.

## Requesting User UAT

Use this when:
- High-scrutiny package with a major bump
- CI failure you can't safely fix
- Changelog mentions behavior changes that touch core features but don't break CI

Tell the user:
1. **What package** and what version change
2. **Why you're flagging it** (what changed)
3. **What to test** — specific behaviors or flows to exercise manually

Example:
> `@supabase/supabase-js` is bumping from v2 → v3. The changelog notes changes to how auth sessions are persisted and how realtime subscriptions are initialized. Before merging I'd suggest: (1) sign in and out and confirm session survives a page refresh, (2) confirm live updates still appear in the task list. CI passes but these are behaviors unit tests don't cover.
