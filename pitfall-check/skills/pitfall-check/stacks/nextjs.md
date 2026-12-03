# Next.js checklist

Read the installed `next` version from the lockfile first. Caching defaults and several APIs changed between majors (13, 14, 15, 16): judge the code against the installed one, and check `node_modules/next` types or docs when unsure. Note which router each changed file uses (`app/` or `pages/`).

## Static vs dynamic rendering
- A page meant to be static that became dynamic: `cookies()`, `headers()`, `draftMode()`, `searchParams`, `connection()` or an uncached fetch anywhere in its tree (including layouts and shared helpers) opts the route into dynamic rendering. Scenario: a marketing page now hits the server and database on every request.
- A page meant to be dynamic that is rendered at build time: per-request data read without any dynamic API, so the first visitor's data is frozen into the build.
- `export const dynamic = 'force-static'` on a route that reads cookies or headers: they come back empty and auth checks silently pass or fail.
- `generateStaticParams` missing or returning everything (thousands of pages at build) or nothing where `dynamicParams = false` (404s in production).

## Caching and revalidation
- Fetch caching assumed from the wrong version: whether `fetch` is cached by default differs by major. Check the installed version before accepting or flagging a missing `cache` / `next.revalidate` option.
- `revalidate` values that contradict each other across a layout and its pages (the lowest wins), or a `revalidate` on a route that is dynamic anyway.
- Mutations (server actions, route handlers, CMS webhooks) that change data but do not call `revalidatePath` / `revalidateTag` (or the installed version's equivalent), so users see stale content until the timer runs out.
- `revalidateTag` called with a tag that no fetch or cached function actually sets. Check the tag strings match.
- `unstable_cache`, `'use cache'` or `cache()` keyed without the arguments that make the result differ (user ID, locale), so one user's result is served to another.

## Per-user data at the CDN
- Responses that include per-user data (session, cart, prices, permissions) on a route that is statically rendered, ISR, or sent with `Cache-Control: public` / `s-maxage`. Scenario: user B is served user A's page from the CDN. 🔴
- Route handlers (`GET`) whose output depends on cookies or auth but that are cached or carry public cache headers.
- Middleware that personalises a response without varying the cache key.

## Server/client boundary
- Server-only code or secrets imported into a client component: env vars without the public prefix read on the client (empty in the browser), or with the public prefix holding a secret (shipped to everyone). 🔴
- Server modules missing `import 'server-only'` where a client import would leak DB clients or keys.
- Server actions that trust their arguments: every server action is a public POST endpoint and must check auth and validate input itself. 🔴
- Non-serializable props (functions, class instances, Dates in older versions) passed from server to client components.

## Unnecessary `'use client'`
- `'use client'` added to a page or layout to make one hook work, pushing the whole subtree (and its data fetching) to the client. Fix: move the interactive part into a small client component.
- Data fetched in `useEffect` in a client component where the App Router could fetch it on the server.

## Pages Router vs App Router
- Pages Router patterns in `app/` (`getServerSideProps`, `getStaticProps`, `next/router`, `_app` assumptions, API routes as `pages/api` handlers in `app/`) or App Router patterns in `pages/` (`next/navigation` hooks, server components, `generateMetadata`). These fail silently or at build.
- `next/head` in the App Router instead of the `metadata` export.
- Route handlers that use the `pages/api` `(req, res)` signature inside `app/`.
- Version-specific APIs used on the wrong version: e.g. `cookies()`, `headers()`, `params` and `searchParams` are async in newer majors and sync in older ones. Check the installed version.

## Other common AI mistakes
- `redirect()` or `notFound()` called inside `try/catch`, which swallows them (they work by throwing).
- `next/image` with remote hosts not configured, or `unoptimized` added to silence the error.
- Middleware matcher that skips the new route, so the auth check in middleware never runs for it.
