# 11. Rules and checklist

## Rules

1. Only the host has native code, creates the store and renders the `<Provider>`.
2. A mini app imports only from the SDK.
3. Every lib used by the host and a mini app is in the singleton list, with subpaths.
4. Host `eager: true`, mini app `eager: false`, `requiredVersion` = installed version.
5. The SDK exports factories (`createAppStore`, `createApi`), not instances. The exception is `listenerMiddleware`, a module-level instance everyone subscribes to ([chapter 8](08-mini-app-communication.md#6-side-effects-listener-middleware)).
6. Mini app state enters through `slice.injectInto(rootReducer)`, with a prefixed name.
7. API only in a thunk, inside the owner's duck.
8. A derived selector uses `createSelector`.
9. If the SDK API, native code or the root store shape changed → bump the `runtimeVersion`.
10. Load mini apps with `lazy(() => import('cards/App'))` + `Suspense` + `ErrorBoundary` in the host, so a network failure does not take the app down.
11. A mini app never imports or exposes another one's duck. A subject for everyone: contract in the SDK ([chapter 8](08-mini-app-communication.md)). A subject of a single mini app: an event documented by whoever dispatches it ([chapter 9](09-direct-contracts.md)).
12. The token lives only in the SDK HTTP client and in the host Keychain, never in the store. The refresh lives in `createApi` ([chapter 10](10-token-refresh.md)).
13. A reducer only computes state. "When" and "if" rules go in a thunk. An effect when something happens goes in a listener, registered with `listenerMiddleware.startListening` at the top of a duck file, never in a component.

## Checklist before merge

- [ ] Does any mini app import point to the host or another mini app?
- [ ] Did a new lib used in more than one package go into `shared-deps.json`?
- [ ] Does the new lib have native code? Then it went into the host and the `runtimeVersion` was bumped.
- [ ] Did the version of any lib in `shared-deps.json` change? Then the `runtimeVersion` was bumped.
- [ ] Does the new slice have a prefixed name and is it injected, not added in the host?
- [ ] Does any component call `fetch`?
- [ ] Does any selector create a new array/object without `createSelector`?
- [ ] Does any component read `state.<slice>` directly, instead of using the duck's selector?
- [ ] Is global data loaded by the host and only read by the mini apps?
- [ ] Does any mini app import another one's action, or listen by string to an event that is not in the docs of whoever dispatches it?
- [ ] Is any listener registered inside a component?
- [ ] Is a mini app's new event in its docs, with the owner's name (`catalog/...`) and the `payload` shape?
- [ ] Does the new slice keep user data? Then it handles `loggedOut`.
- [ ] Does any thunk handle the 401 or refresh the token on its own?
- [ ] Does any slice keep a token?
- [ ] Does any reducer dispatch an action, call the API or run an effect?
- [ ] Does any mini app copy a global state (another duck's "loading", for example) into its own slice with `addCase`, instead of reading the SDK selector?
- [ ] Is the new action an announcement ("the user logged out"), and not an order to another package ("clear the cards")?
- [ ] Is an effect that must run on every logout (token, Keychain) in the host, and not in a mini app?
- [ ] Does any SDK file use `@/` instead of a relative import?
- [ ] Does any alias point to another package's folder?
- [ ] (Separate repos) Does the mini app use the exact version of the SDK and of its `peerDependencies`?

## Common errors and cause

| Symptom | Likely cause |
|---|---|
| `could not find react-redux context value` | `react-redux` is not a singleton, or the mini app created its own `<Provider>` |
| `Invalid hook call` | two copies of `react` |
| Mini app state disappears on reopen | slice injected with the same name by another mini app |
| Works in dev, breaks in production | `requiredVersion` not set (nobody warns that the version diverged) |
| After logout, the next user sees the previous user's data | The mini app slice does not handle `loggedOut` |
| Log out button does nothing after reopening the app | Logout lives in a mini app that was not loaded |
| User lands on login for no reason when several screens load together | Parallel refreshes with a rotating refresh token |
| Mini app stays "loading" forever, or shows the screen too early, when opened in the middle of a load | It copied a global state with `addCase` and missed an event that happened before it was injected |
| A mini app stopped reacting to an event after another one's deploy | Whoever dispatches renamed or removed the event without dispatching the old one too for a while |
| Installed app breaks after a mini app deploy | SDK API changed without bumping `runtimeVersion` |
| Mini app tab falls into the `ErrorBoundary` only on the Android emulator, in dev | Missing `adb reverse tcp:<port> tcp:<port>` for the mini app port |
