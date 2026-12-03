# pitfall-check

A skill that reviews AI-written code for the mistakes AI agents typically make, and gives a merge verdict. It is a skill, not a hook: it runs when you ask for it.

```
/plugin install pitfall-check@kumpan-mods
```

## Use

Ask in your own words, for example:

- "Run a pitfall check on this branch" (compares against the default branch, usually `main`)
- "Pitfall check against `develop`"
- "Review the whole repo for AI pitfalls" (audit mode)

You can also call it directly with `/pitfall-check`.

## What it does

1. **Branch mode** (default): reads `git diff <base>...HEAD`, then the code around each change (callers, schema, tests), not just the diff.
2. **Audit mode**: maps the risk areas first (auth, permissions, API routes, migrations, cache config, env and secrets), reviews them in that order, and hands areas to subagents in a large repo.
3. Detects the stack from `package.json`, lockfiles, `requirements.txt` and the like, loads only the matching checklist (Next.js, Payload CMS, Angular), and judges API usage against the installed version. When it is not sure an API exists in that version, it says so.

It checks for:

| | |
| --- | --- |
| 🔴 Security | missing server-side auth and permission checks, unvalidated input, secrets in client code or logs, injection, SSRF, cookies, CORS, CSRF |
| 🔴 Irreversible | DB migrations, deletes, bulk updates, DNS/CDN rules, infra: always flagged |
| 🟠 Test cheating | tests changed alongside the code, special cases to make tests pass, swallowed errors, `ts-ignore`/`any`, `skip`/`only`, stubs that look finished |
| 🟡 Performance | N+1 queries, missing indexes, unbounded loops, no pagination or timeouts |
| 🟡 Architecture | new patterns where one exists, logic in the wrong place, scope creep, works locally but not in production |
| 🟡 APIs | hallucinated or outdated APIs for the installed version |

## Report

```
Merge verdict: OK | OK after fixes | Stop
```

Then at most about 10 findings, most severe first, each with `file:line`, a concrete scenario where it breaks, and a suggested fix. No scenario means no finding, and there are no style nits. Unconfirmed problems are marked "suspected". If nothing is found it lists what was checked. It always ends with the irreversible steps a human must read.

It replies in the language you write in.

## Good to know

- It reviews; it does not change code unless you ask it to.
- It is a second pair of eyes, not a replacement for human review of anything in the irreversible list.
- Stack checklists live in `skills/pitfall-check/stacks/`. To add a stack, add a file there and a row to the table in `SKILL.md`.
