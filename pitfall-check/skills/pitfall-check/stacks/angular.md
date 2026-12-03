# Angular checklist

Read the installed `@angular/core` and `rxjs` versions from the lockfile. Signals, standalone components, the new control flow, `takeUntilDestroyed` and zoneless change detection arrived in different majors: judge the code against the installed ones and check `node_modules` types when unsure.

## Change detection
- `OnPush` components that mutate inputs or arrays in place, so the view does not update.
- Data changed outside Angular's zone (third-party callbacks, `setTimeout` in `runOutsideAngular`) without marking for check; or in a zoneless app, state changed outside signals with no `markForCheck`.
- Function calls or heavy getters in templates that run on every change detection cycle; `*ngFor` / `@for` without `trackBy` / `track` on large or frequently updated lists.
- `ChangeDetectorRef.detectChanges()` sprinkled in to make a view update, hiding the real cause.
- `ExpressionChangedAfterItHasBeenCheckedError` silenced with `setTimeout` instead of fixing the data flow.

## Leaking subscriptions
- `subscribe()` in a component or directive with no unsubscribe: no `takeUntilDestroyed`, `takeUntil(destroy$)`, `async` pipe, or stored subscription cleaned up in `ngOnDestroy`. Scenario: navigating back and forth stacks duplicate handlers and requests.
- `takeUntilDestroyed()` called outside an injection context (e.g. in `ngOnInit`) without passing a `DestroyRef`: it throws at runtime.
- `takeUntil` placed before other operators (e.g. before `switchMap`), so the inner observable keeps running.
- Long-lived subscriptions in services that are provided per component.

## RxJS mistakes
- Nested `subscribe` inside `subscribe` instead of `switchMap` / `mergeMap` / `concatMap` / `exhaustMap`. Scenario: rapid input fires overlapping requests that resolve out of order.
- The wrong flattening operator: `mergeMap` for search-as-you-type (stale results win), `switchMap` for saves (cancels writes).
- `catchError` that returns `EMPTY` or a default and hides failures, or that ends the outer stream so it never emits again.
- `shareReplay` without `refCount` where the source should stop, or missing where an HTTP call runs once per subscriber.
- Subjects exposed publicly instead of `asObservable()`.

## Signals vs observables
- Mixing both for the same state, so the two copies drift.
- `toSignal` called outside an injection context, or without `initialValue` where `undefined` breaks the template.
- `effect()` used to set other signals (prefer `computed`), or effects that write signals in versions that disallow it by default.
- Signal values mutated in place (`sig().push(x)`) instead of `set` / `update`, so nothing reacts.

## Security
- `bypassSecurityTrustHtml` / `Url` / `ResourceUrl` / `Script` / `Style` on any value that can contain user or CMS input: this turns off Angular's sanitisation and allows XSS. 🔴
- `[innerHTML]` with untrusted content combined with a bypass, or direct DOM writes via `ElementRef.nativeElement.innerHTML`.
- Route guards as the only permission check: the API behind it must check too. 🔴
- Secrets or API keys in `environment.ts` (shipped to the browser).

## Other common AI mistakes
- NgModule patterns in a standalone app (or the reverse), duplicate providers creating a second instance of a "singleton" service.
- Old `*ngIf` / `*ngFor` mixed with `@if` / `@for` inconsistently in new code, or new control flow used on a version that lacks it.
- `HttpClient` calls with no error handling, or subscribed in the service so callers cannot cancel.
