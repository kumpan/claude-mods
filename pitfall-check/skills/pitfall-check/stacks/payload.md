# Payload CMS checklist

Read the installed `payload` version from the lockfile. Config shape, hook arguments and the Local API changed between 2.x and 3.x (3.x runs inside Next.js: read `nextjs.md` too). Check `node_modules/payload` types when unsure.

## Access control
- Access functions that return `true` too broadly: `read: () => true` on a collection with drafts, private fields or per-user documents; `update` / `delete` that only check `Boolean(req.user)` so any logged-in user (including customers in a shared users collection) can edit anyone's documents. 🔴
- Access that should return a query constraint (`{ owner: { equals: req.user.id } }`) but returns a boolean, so users see every document.
- Missing `access` on a new collection or global: check what the default is in the installed version before deciding whether that is open or closed.
- Field-level access missing on sensitive fields (roles, emails, prices, internal notes) when collection access is open for reading. Check `roles` fields especially: can a user update their own role? 🔴
- `admin` / `hidden` / `condition` used as if they were security. They only change the admin UI; the REST and GraphQL APIs still expose the field.
- Drafts and versions: `read` access that does not hide drafts (`_status`) from the public, so unpublished content leaks.

## Local API bypassing access
- `payload.find` / `findByID` / `update` / `delete` called from a route, server action or server component on behalf of a user without `overrideAccess: false` and `user`. The Local API skips access control by default, so the endpoint returns or changes whatever the caller asks for. 🔴
- `overrideAccess: true` passed explicitly where it is not needed.
- `req` not passed into nested Local API calls inside hooks, so they run outside the transaction and without the user.

## Hooks
- `afterChange` / `afterDelete` that should trigger revalidation of the frontend (revalidatePath / revalidateTag, or a webhook to the site) but does not, so editors publish and nothing changes on the site. Also check it covers globals, deletes and unpublishing, not just publish.
- Revalidation that runs on every draft autosave instead of only when the published version changes.
- Hooks that call `payload.update` on the same document, causing an infinite loop, or without `context` flags to stop recursion.
- `beforeChange` that trusts `data` for fields the user should not set (owner, author, price) instead of setting them from `req.user` or the server.
- Heavy or external work (emails, API calls) in a `before*` hook that blocks or fails the save; errors in `after*` hooks that are swallowed.

## Queries, depth and select
- No `depth` set on Local API or REST calls that only need IDs, so every relationship is populated (slow, and can leak related documents the caller may not read when access is bypassed).
- High `depth` in loops: an N+1 on relationships.
- Missing `select` / `limit` / `pagination` on large collections; `limit: 0` or `pagination: false` on collections that grow.
- Queries on fields without `index: true` used in hot paths.

## Migrations and config
- Schema changes on Postgres or SQLite adapters without a generated migration, or `push` mode relied on in production. 🔴 Irreversible: flag all migrations.
- Field renames that drop the old column and lose data.
- Secrets (`PAYLOAD_SECRET`, DB URL) read on the client or committed.
