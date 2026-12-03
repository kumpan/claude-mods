---
name: pitfall-check
description: Review AI-written code for typical AI pitfalls (missing server-side auth checks, irreversible migrations and deletes, tests changed to pass, swallowed errors, N+1 queries, hallucinated or outdated APIs) and give a merge verdict. Use when the user asks to check, review or audit code an AI wrote, asks "is this safe to merge", or asks to review a branch or the whole repo for AI mistakes.
---

# Pitfall check

Review code an AI wrote the way a careful senior reviewer would: look for what AI agents typically get wrong, prove each problem with a concrete scenario, and say whether it can merge.

Reply in the language the user writes in. Keep code, file paths and identifiers as they are.

## 1. Pick the mode

**Branch mode (default).** Review the current branch against its base.

1. Base: the one the user names, otherwise the remote default branch (`git symbolic-ref refs/remotes/origin/HEAD`, used as `origin/<name>` so a stale local copy does not widen the diff), falling back to `main`, then `master`. If the diff is empty (for example you are on the base branch) and there is no uncommitted work, say so and ask what to review instead of reporting "nothing found".
2. `git diff <base>...HEAD --stat`, then `git diff <base>...HEAD`. Include uncommitted work too (`git diff HEAD`) if there is any, and say that you did.
3. `git log <base>..HEAD --oneline` for intent.
4. Read the code around each change, not just the hunks: the whole function, its callers, the route or component it belongs to, the schema it writes to, and the tests that cover it. Most real problems sit in what the diff did *not* change (a check that exists on one route but not the new one, a caller that now gets `null`).

**Audit mode.** When the user asks to review the whole repo or a whole area.

1. Map the risk areas first, before reading code in depth:
   - auth and session handling, permission and access checks
   - API routes, server actions, webhooks, RPC handlers
   - database migrations, schema, raw queries
   - cache and CDN config, rendering mode, revalidation
   - env and secrets handling, config files, CI and infra code
   - file uploads, outbound requests, payment and email flows
2. Review them in that priority order. List the areas and files you chose before you start.
3. If the repo is large (roughly more than one area that would take dozens of files to read), give each area to a subagent with: the area, its files, the stack files you loaded, the checklist below, and the instruction to return findings in the report format with `file:line` and a scenario. Merge and de-duplicate their findings yourself, and drop any without a scenario.

## 2. Detect the stack and versions

Read the manifests that exist: `package.json` and its lockfile, `requirements.txt` / `pyproject.toml` / `poetry.lock`, `composer.json`, `Gemfile.lock`, `go.mod`, `Cargo.toml`, and so on. In a monorepo, read the manifest of the package the change is in.

Then read only the matching stack files from the `stacks/` folder next to this file:

| Signal | File |
| --- | --- |
| `next` in dependencies | `stacks/nextjs.md` |
| `payload` or `@payloadcms/*` in dependencies | `stacks/payload.md` (Payload on Next.js: read `nextjs.md` too) |
| `@angular/core` in dependencies | `stacks/angular.md` |

No matching file: use the general checklist only.

Judge every API against the **installed** version (lockfile first, then the manifest range). Never guess what a version supports. If you are not sure whether an API, option or default exists in that version, check the package's types or source in `node_modules` (or the equivalent), and if you still cannot tell, say so in the finding instead of asserting it.

## 3. Checklist

Severity: 🔴 must fix before merge, 🟠 likely wrong and hides problems, 🟡 should fix. Stack-file items marked 🔴 are 🔴; unmarked ones take the severity of the matching category below (security or data loss 🔴, hidden failures 🟠, everything else 🟡).

### 🔴 Security
- Auth and permission checks that happen only on the client, only in the UI, or only in middleware that the new route bypasses. Every server entry point must check who the caller is and whether they may touch *this* record (not just "is logged in").
- Input not validated on the server: missing schema validation, trusting IDs, roles, prices or owner fields from the request body.
- Secrets in client bundles (public env prefixes, values imported into client components), in logs, error messages or responses.
- Injection: string-built SQL, shell commands, `eval`, unsanitized HTML, path traversal in file paths.
- SSRF: fetching a URL or host that comes from user input without an allowlist.
- Cookies without `HttpOnly` / `Secure` / `SameSite`, CORS reflecting any origin with credentials, state-changing GET requests, missing CSRF protection where the framework does not provide it.

### 🔴 Irreversible
Always list these in the irreversible-steps section of the report, even when they look correct, so a human reads them. They count as 🔴 findings (and toward the verdict) only when you have a concrete scenario where they lose data or break production:
- DB migrations (drops, renames, type changes, `NOT NULL` without default, data backfills), especially ones that cannot be rolled back or lock large tables.
- Deletes, bulk updates, cascade changes, anything that rewrites production data.
- DNS, CDN, redirect, firewall and cache rules; infra-as-code; CI deploy steps; cron jobs.
- Sending email, charging money, calling external write APIs from a script or migration.

### 🟠 Test cheating
- Tests changed or removed in the same change as the code they test, especially assertions loosened or expected values updated to match new output.
- Special cases in production code that only make a test pass (checks for test IDs, `NODE_ENV === 'test'` branches, hard-coded return values).
- Swallowed errors: empty `catch`, `catch` that logs and continues, fallbacks that hide failure (`?? []`, `|| {}`) on data that must exist.
- `@ts-ignore`, `@ts-expect-error`, `as any`, `any`, non-null `!` added to silence the compiler; lint rules disabled inline.
- `.skip`, `.only`, `xit`, commented-out tests, lowered coverage thresholds.
- Stubs that look finished: `TODO` bodies, mocked data in production paths, functions that return success without doing the work.

### 🟡 Performance
- N+1 queries: a query or fetch inside a loop or per-item render.
- Queries filtering or sorting on columns with no index, especially new ones in a migration.
- Unbounded loops, recursion or result sets; missing pagination or `limit`.
- Outbound calls with no timeout or retry limit.

### 🟡 Architecture
- A new pattern, helper or dependency where the codebase already has an established one (a second HTTP client, date library, state store, validation library).
- Logic in the wrong place: business rules in UI components, data access in views, duplicated logic that should call the existing function.
- Scope creep: unrelated files changed, refactors nobody asked for mixed into a feature.
- Works locally but not in production: reliance on the local filesystem, in-memory state across requests on serverless, missing env vars in deploy config, hard-coded localhost URLs.

### 🟡 Hallucinated or outdated APIs
- Functions, options, config keys or imports that do not exist in the installed version.
- APIs that were deprecated or changed in the installed major version (old router patterns, removed options).
- Check suspicious ones in `node_modules` types or the package source before reporting, and say what you checked.

## 4. Rules for findings

- **No scenario, no finding.** Each finding needs a concrete way it breaks: who does what, and what goes wrong. "Could be insecure" is not a finding.
- No style nits, naming opinions or formatting.
- If you could not confirm it (code you could not read, runtime behaviour you cannot see), mark it **suspected** and say what would confirm it.
- At most about 10 findings. If there are more, keep the most severe and say how many you left out.
- Do not fix code during the review unless the user asks.

## 5. Report format

```
Merge verdict: OK | OK after fixes | Stop

🔴 <title> — path/to/file.ts:42
Scenario: <who does what, what goes wrong>
Fix: <concrete change>

🟠 ...
🟡 ...

Irreversible steps a human must read:
- path/to/migration.sql — drops column `x`; existing data is lost
```

- Verdict: **Stop** if any 🔴 is confirmed, **OK after fixes** if there is a suspected 🔴 (say what must be confirmed first) or 🟠 or 🟡 findings worth fixing first, **OK** otherwise. Items that are only in the irreversible-steps list do not change the verdict.
- Sort findings 🔴, then 🟠, then 🟡.
- If you found nothing, say so plainly and list the areas and files you checked, so the reader knows what "nothing" covers.
- Always end with the irreversible-steps list. If there are none, write "Irreversible steps: none found."
