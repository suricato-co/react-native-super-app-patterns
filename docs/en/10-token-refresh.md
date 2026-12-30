# 10. Token: who keeps it and who refreshes it

[Chapter 8](08-mini-app-communication.md) put the session in the SDK and ended logout with `loggedOut`. The question that comes right after is still open: **the access token expires. Who refreshes it, and where is it kept?**

Short answer: the **SDK HTTP client** (`createApi`) refreshes it. The tokens live in the **Keychain/Keystore**, through the host. Neither goes through the store.

## Where each piece lives

| Piece | Where it lives | Why |
|---|---|---|
| Access token and refresh token | Keychain/Keystore, through the host `credentials` module | It is native, and native belongs to the host |
| The refresh | In `createApi`, in the SDK | Every API call goes through it |
| The profile and "is logged in" | In the `session` slice, in the SDK ([chapter 8](08-mini-app-communication.md#1-the-sdk-defines-the-contract)) | Screens need to read them |
| The end of the session | The `loggedOut` action | Every slice already reacts to it |

## What not to do

### 1. Handle the 401 in every thunk

```ts
export const loadCards = createAppThunk('cards/list/load', async (_: void, { dispatch, extra }) => {
  try {
    return await extra.api.get<Card[]>('/cards')
  } catch {
    await dispatch(refreshToken()) // ❌
    return extra.api.get<Card[]>('/cards')
  }
})
```

**Why it looks right:** each thunk owns its own call ([chapter 4](04-thunks-api.md#rule)), so it seems natural for it to handle the error too.

**Why not:**

- Every thunk of every mini app has to remember to do it. One forgets, and that screen logs the user out when the token expires.
- The refresh code is repeated in dozens of places, in packages from different teams.
- Two screens open at the same time refresh at the same time. With a rotating refresh token, the second refresh uses a refresh token the first one already invalidated, and the user lands on login for no reason.

### 2. Keep the token in the store

```ts
const initialState: SessionState = { accessToken: null, profile: null, status: 'idle' } // ❌
```

**Why it looks right:** the session is already in the `session` slice, and the token looks like part of it.

**Why not:**

- Everything in the store shows up in Redux DevTools and can be read by any mini app with a selector. A partner mini app now has the user's token.
- If the store is ever persisted (to open the app faster, for example), the token goes with it, outside the Keychain.
- No screen needs the token. Only the HTTP client does.

The store keeps the profile and "is logged in", which screens use. The token stays out.

### 3. Refresh in the `auth` mini app

**Why it looks right:** `auth` does the login, so it looks like the natural owner of the token.

**Why not:** the refresh has to work on every call, including when `auth` was never downloaded. With a saved session, the app reopens straight into the tabs, and `auth` only loads when someone needs to log in ([chapter 8](08-mini-app-communication.md#3-dispatch-the-action-by-name)). If the refresh lived there, the first expired token would log the user out.

`auth` still does the login. It just does not keep or refresh the token.

### 4. The SDK talking straight to the Keychain

```ts
// sdk/src/api/createApi.ts
import * as Keychain from 'react-native-keychain' // ❌
```

**Why it looks right:** the HTTP client needs the token, and the token is in the Keychain. Reading it directly looks like the shortest path.

**Why not:**

- The Keychain is native, and native belongs to the host (rule 1 in [chapter 11](11-rules-checklist.md)). The SDK stops being pure JS.
- The client test now needs a native mock, instead of fake functions.
- The host loses the choice of where and how to store it (Keychain with biometrics, another lib, another policy).

## The solution

### 1. The SDK client receives the token functions

The `createApi` from [chapter 4](04-thunks-api.md#http-client-via-extraargument) received only the URL. Now it accepts an optional second argument: `storage`, with three functions the host provides. The code comes in four small parts: `send` makes the call, `callRefresh` swaps the tokens, `refresh` makes sure there is one swap at a time and `request` puts it all together.

`sdk/src/api/createApi.ts`:

```ts
export type Tokens = { accessToken: string; refreshToken: string }

// What the host gives the client.
export type TokenStorage = {
  getTokens: () => Promise<Tokens | null>
  saveTokens: (tokens: Tokens) => Promise<void>
  onSessionExpired: () => void
}

export const createApi = (baseUrl: string, storage?: TokenStorage) => {
  // Makes the call with the current access token.
  const send = async (path: string, options: RequestInit = {}) => {
    const tokens = await storage?.getTokens()
    const authorization = tokens ? { Authorization: `Bearer ${tokens.accessToken}` } : {}

    return fetch(`${baseUrl}${path}`, {
      ...options,
      headers: { 'Content-Type': 'application/json', ...authorization }
    })
  }

  // Swaps the refresh token for new tokens. Returns whether it worked.
  const callRefresh = async () => {
    const tokens = await storage?.getTokens()

    if (!tokens) {
      return false
    }

    const response = await fetch(`${baseUrl}/auth/refresh`, {
      body: JSON.stringify({ refreshToken: tokens.refreshToken }),
      headers: { 'Content-Type': 'application/json' },
      method: 'POST'
    })

    if (!response.ok) {
      return false
    }

    await storage?.saveTokens(await response.json())

    return true
  }

  // One refresh at a time: whoever comes later waits for the one already running.
  let refreshing: Promise<boolean> | null = null

  const refresh = () => {
    if (!refreshing) {
      refreshing = callRefresh().finally(() => {
        refreshing = null
      })
    }

    return refreshing
  }

  const request = async (path: string, options?: RequestInit) => {
    let response = await send(path, options)

    // Expired token: refresh and try again, only once.
    if (response.status === 401 && storage) {
      const renewed = await refresh()

      if (!renewed) {
        storage.onSessionExpired()
        throw new Error('Session expired')
      }

      response = await send(path, options)
    }

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }

    return response.json()
  }

  return {
    get: <T>(path: string): Promise<T> => request(path),
    post: <T>(path: string, body?: unknown): Promise<T> => request(path, { body: JSON.stringify(body), method: 'POST' }),
    setTokens: (tokens: Tokens) => storage?.saveTokens(tokens)
  }
}

export type Api = ReturnType<typeof createApi>
```

`sdk/src/index.ts` also exports the types, which the host and `auth` use:

```ts
export type { Tokens, TokenStorage } from './api/createApi'
```

The flow, on any call:

```
thunk → extra.api.get('/cards')
      → 401
      → the client calls /auth/refresh with the refresh token
          → it worked: saves the new tokens and repeats the call once
          → it failed: onSessionExpired() → loggedOut
```

**Why in the client:** every thunk, from the SDK, the host or a mini app, already receives this client as `extra.api` ([chapter 4](04-thunks-api.md#sdk-api-and-mini-app-api)). The refresh works for all of them, in one place, and no thunk knows it exists.

**Why the second argument is optional:** without it, the client sends no token and does not refresh. The calls in [chapter 3](03-store-rtk-duck.md#the-host-creates-the-store-and-the-provider) and the `brokerClient` from [chapter 4](04-thunks-api.md#mini-app-that-talks-to-another-backend), which pass only the URL, keep working.

### 2. The details that matter

**One refresh at a time.** If five calls get a 401 together, only the first calls `/auth/refresh`. The others find `refreshing` already set and wait for the same refresh. Without it, with a rotating refresh token (each refresh returns a new refresh token and invalidates the old one), the second refresh would use an already invalidated refresh token and fail.

**Repeat only once.** After refreshing, `request` calls `send` again, but does not check for a 401 a second time. If the server answers 401 again, it becomes a regular error, instead of a refresh loop.

**`callRefresh` uses `fetch` directly.** If it went through `request`, a 401 from the refresh itself would trigger another refresh.

**Refresh failed? That is a logout.** The refresh token expired too, or was revoked. There is nothing left to do but ask for login again. The client calls `onSessionExpired`, and the host dispatches `loggedOut`.

### 3. The host connects the client to the Keychain and to `loggedOut`

`host/src/auth/credentials.ts`:

```ts
import * as Keychain from 'react-native-keychain'

import type { Tokens } from '@my-org/sdk'

// The client asks for the tokens on every call: keep them in memory so it does not hit the Keychain every time.
let cache: Tokens | null = null
let loaded = false

export const getTokens = async () => {
  if (!loaded) {
    const entry = await Keychain.getGenericPassword()
    cache = entry ? JSON.parse(entry.password) : null
    loaded = true
  }

  return cache
}

export const saveTokens = async (tokens: Tokens) => {
  cache = tokens
  await Keychain.setGenericPassword('session', JSON.stringify(tokens))
}

export const clearCredentials = async () => {
  cache = null
  await Keychain.resetGenericPassword()
}
```

`host/src/App.tsx`:

```tsx
import { createApi, createAppStore, listenerMiddleware, loggedOut } from '@my-org/sdk'

import { clearCredentials, getTokens, saveTokens } from './auth/credentials'

const api = createApi('https://api.example.com', {
  getTokens,
  // The store is declared right below. That is fine: this only runs when a call fails.
  onSessionExpired: () => store.dispatch(loggedOut()),
  saveTokens
})

const store = createAppStore({ api })

listenerMiddleware.startListening({ actionCreator: loggedOut, effect: clearCredentials })
```

The listener is the same one from [chapter 8](08-mini-app-communication.md#the-required-effect-stays-in-the-host). When the refresh fails, the whole chain is already in place:

1. The client calls `onSessionExpired`, and the host dispatches `loggedOut`.
2. Each slice goes back to its `initialState` ([chapter 8](08-mini-app-communication.md#4-each-mini-app-clears-its-own-state)).
3. The host listener clears the Keychain.
4. `RootNavigator` sees `selectIsLoggedIn` as false and shows the login ([chapter 8](08-mini-app-communication.md#5-the-host-switches-screens-on-its-own)).

Nobody wrote new code for "the token expired and could not be refreshed". It is the same path as the Log out button.

**Why the host hands over functions, and not the token:** the token changes on every refresh. With functions, the client always asks for the current one, and the host still decides where it lives.

### 4. `auth` saves the tokens on login

`auth` does not talk to the Keychain. It hands the tokens to the client, which passes them to the host.

`mini-app-auth/src/ducks/login/login.thunks.ts` (the `submitLogin` from [chapter 8](08-mini-app-communication.md#3-auth-writes-to-the-global-session), now with the tokens):

```ts
import { createAppThunk, loggedIn, type Profile, type Tokens } from '@my-org/sdk'

import type { Credentials } from './login.types'

type LoginResponse = { profile: Profile; tokens: Tokens }

export const submitLogin = createAppThunk('auth/login/submit', async (credentials: Credentials, { dispatch, extra }) => {
  const { profile, tokens } = await extra.api.post<LoginResponse>('/login', credentials)

  await extra.api.setTokens(tokens)
  dispatch(loggedIn(profile))
})
```

**Why yes:** the tokens go from the login response straight to the Keychain, without going through the store. `loggedIn` carries only the profile.

**Why the order matters:** `loggedIn` makes the host swap login for the tabs, and the tabs start calling the API right away. The tokens have to be saved first.

## When the app opens

Nothing changes. The `loadProfile` the host dispatches on start ([chapter 4](04-thunks-api.md#in-the-host-greeting-with-the-user-profile)) goes through the same client. If the saved access token expired while the app was closed, the first call gets a 401, the client refreshes and repeats. If the refresh token expired too, the user goes to login.

## What changed? Do you need to bump the `runtimeVersion`?

| Change | Bump? | Why |
|---|---|---|
| The refresh logic or the header in `createApi` | **Yes**, and a new APK | The SDK that runs is the APK's ([chapter 5](05-versions.md#something-confusing-the-sdk-that-runs-is-the-apks)) |
| The `/auth/refresh` path or the response format | **Yes**, and a new APK | It lives inside `createApi` |
| The host `credentials` module | New APK | It is host code |
| `submitLogin` or the login screens | No | It is `auth` code, published to the CDN |

That is why it pays to keep the client **small and stable**: refresh on 401, one refresh at a time, repeat only once and, if it fails, log out. The contract with the backend (`/auth/refresh`, `{ accessToken, refreshToken }`) also almost never changes. What changes often, the login flow, stays in `auth` and ships through the CDN.

## Test

The client is a plain function over `fetch`. The test swaps `fetch` and passes in-memory token functions:

```ts
import { createApi, type Tokens } from '@my-org/sdk'

// The tokens live in a variable, in place of the Keychain.
let tokens: Tokens = { accessToken: 'old', refreshToken: 'r1' }

const storage = {
  getTokens: async () => tokens,
  onSessionExpired: jest.fn(),
  saveTokens: async (next: Tokens) => {
    tokens = next
  }
}

const reply = (status: number, body: unknown = {}) => ({ json: async () => body, ok: status < 400, status })

// The fake server: refresh returns new tokens, and the other routes only accept the new token.
const fetchMock = jest.fn(async (url: string) => {
  if (url.endsWith('/auth/refresh')) {
    return reply(200, { accessToken: 'new', refreshToken: 'r2' })
  }

  return tokens.accessToken === 'new' ? reply(200, []) : reply(401)
})

global.fetch = fetchMock

const api = createApi('https://api.test', storage)

await Promise.all([api.get('/cards'), api.get('/accounts')])

const refreshCalls = fetchMock.mock.calls.filter(([url]) => url.endsWith('/auth/refresh'))

expect(refreshCalls).toHaveLength(1)
expect(storage.onSessionExpired).not.toHaveBeenCalled()
```

Two calls get a 401 at the same time, and the refresh happens only once. To test logout, make `/auth/refresh` answer 401 and check that `onSessionExpired` was called.

## Summary

| Option | Why not / why yes |
|---|---|
| Handle the 401 in every thunk | Repeated everywhere; one forgotten logs the user out; parallel refreshes |
| Token in the store | Visible in DevTools and to any mini app |
| Refresh in `auth` | `auth` may not even be loaded |
| SDK reading the Keychain | Native in the SDK; the test needs a native mock |
| **Refresh in `createApi`, tokens in the host Keychain, failure becomes `loggedOut`** | **One place, for every call; the token never goes through the store** |
