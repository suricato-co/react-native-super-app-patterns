# 8. Communication between mini apps

The [import rule](01-architecture.md#the-import-rule) says a mini app never imports from another one. But sooner or later, a mini app needs something to happen in another one's state. This chapter uses a concrete case, logout, to show the right path and why the most obvious paths go wrong.

## The case

Two mini apps:

- **`home`**: the start screen, with a **Log out** button.
- **`auth`**: the login screens. Today it also keeps the session in its own slice, `auth/session`, with a `logout` reducer.

`mini-app-auth/src/ducks/session/session.slice.ts` (as it is today):

```ts
const slice = createSlice({
  initialState,
  name: 'auth/session',
  reducers: {
    logout: () => initialState
  }
})

export const authSessionSlice = slice.injectInto(rootReducer)
export const { logout } = authSessionSlice.actions
```

The question: **how does the `home` button dispatch the `logout` that lives in `auth`?**

Short answer: it doesn't. `logout` should not live in `auth`. The rest of the chapter explains why and shows where it lives.

## What not to do

Every option below "works" on the first test. Each one breaks in a different way later.

### 1. Import the `auth` duck in `home`

```ts
// mini-app-home/src/screens/HomeScreen.tsx
import { logout } from '../../../mini-app-auth/src/ducks/session' // ❌
```

**Why it looks right:** in the monorepo, it compiles. TypeScript even autocompletes the name.

**Why not:**

- It breaks the import rule from [chapter 1](01-architecture.md#the-import-rule). With [separate repos](06-separate-repos.md), it does not even compile.
- The `home` Rspack compiles **a copy** of the `auth` slice into the `home` bundle. Now there are two slices named `auth/session`. `injectInto` keeps the one that came in first and only complains in the console in dev. In production, nobody finds out.
- `home` is stuck with the `auth` of the day it was compiled. The `auth` team renames the action or changes the state, publishes, and the `home` button stops working without any build error.

### 2. Expose the `auth` duck through Module Federation

```js
// mini-app-auth/rspack.config.mjs
exposes: { './App': './src/App', './session': './src/ducks/session' } // ❌
```

```ts
// mini-app-home
const { logout } = await import('auth/session') // ❌
```

**Why it looks right:** on paper it does not break the import rule. `home` does not import `auth` source code; it loads it at runtime, like the host does.

**Why not:**

- To log out, `home` has to download `auth` from the CDN. Without internet, or with the CDN down, the Log out button does not work. Logout is exactly the thing that most needs to always work.
- The exposed module becomes a contract between two mini apps that publish on their own. The `runtimeVersion` does not cover that contract: it covers APK + SDK ([chapter 5](05-versions.md)). Nothing warns when `auth` changes what it exposes.
- `home` becomes a remote and a consumer at the same time, and every mini app that does the same adds one more edge to the dependency graph between deploys.

### 3. Dispatch the action by name

```ts
dispatch({ type: 'auth/session/logout' }) // ❌
```

**Why it looks right:** it imports nothing. It is just a string. And it does work, because the `auth` reducer matches on `type`.

**Why not:**

- It is a contract that is not written down anywhere. The `auth` team does not know `home` depends on that string. A rename breaks `home` silently.
- No types: TypeScript checks neither the `type` nor the `payload`.
- `auth` may not even be loaded. With a saved session, the app reopens straight into the tabs and `auth` is never downloaded. Its slice is not in the store, and the action goes through with no effect: the Log out button does nothing.

Of the three, this is the closest to the right answer: **an action as the contract**. What is missing is for the contract to live somewhere everyone imports and that has a version: the SDK.

> This holds for the session, which is global state. An event a mini app publishes for whoever wants to hear it, with the name and the shape written in its docs, is something else: it is the direct contract from [chapter 9](09-direct-contracts.md).

### 4. An event emitter outside Redux

```ts
DeviceEventEmitter.emit('logout') // ❌
```

**Why it looks right:** it is the classic way to decouple whoever announces from whoever reacts.

**Why not:**

- It creates a second communication channel next to the store. What goes through it does not show up in Redux DevTools or in the tests that create the store ([chapter 4](04-thunks-api.md#testing-the-thunk)).
- The event name is a string with no owner, with the same problem as option 3.
- The listener only exists if `auth` has already loaded, and with a saved session it may never have been downloaded (option 3).

The store already is an event bus: every action goes through every slice. You do not need another one.

### 5. The host passes a callback through props

```tsx
<HomeApp onLogout={() => store.dispatch(logout())} /> // ❌
```

**Why it looks right:** the host knows everyone, so it builds the bridge.

**Why not:** it only pushes the problem along. Now the one that needs to import `logout` from `auth` is the host, and the host does not import from mini apps either. On top of that, the prop becomes part of the type in `remotes.d.ts` and has to be passed to every mini app that has a Log out button.

## The right question: who owns the session?

[Chapter 4](04-thunks-api.md#sdk-api-and-mini-app-api) decides where state lives with the question "who uses this data?". For the session:

| Who | Uses the session to |
|---|---|
| `home` | Show the name and log out |
| `auth` | Log in |
| `cards`, `investments`, ... | Clear the user's data on logout |
| host | Decide whether to show login or the tabs |

Everyone uses it. So the session is **global**, and its duck lives in the **SDK**, in the `session` duck that chapter 4 already created for the profile.

`auth` loses nothing: it still owns the login **screens** and their state (form, error, SMS code step). What leaves it is the session **data**. The owner of the screen and the owner of the data can be different packages.

**Why yes:** logout becomes SDK API, with types and with a version. Any mini app imports it from `@my-org/sdk`, which is the only import allowed.

**Why not keep it in `auth` and just expose it:** that is option 2 above. The data belongs to everyone, so it is kept by what everyone already loads.

## The solution

### 1. The SDK defines the contract

`sdk/src/ducks/session/session.actions.ts`:

```ts
import { createAction } from '@reduxjs/toolkit'

import type { Profile } from './session.types'

// The fact: "the user logged in" and "the user logged out".
export const loggedIn = createAction<Profile>('session/loggedIn')
export const loggedOut = createAction('session/loggedOut')
```

`sdk/src/ducks/session/session.thunks.ts` (the `loadProfile` from chapter 4, plus `logout`):

```ts
import { createAppThunk } from '../../store/createAppThunk'
import { loggedOut } from './session.actions'
import type { Profile } from './session.types'

export const loadProfile = createAppThunk('session/profile/load', async (_: void, { extra }) => {
  return extra.api.get<Profile>('/me')
})

// The process: tell the server and, whether it works or not, log out locally.
export const logout = createAppThunk('session/logout', async (_: void, { dispatch, extra }) => {
  try {
    await extra.api.post('/logout')
  } finally {
    dispatch(loggedOut())
  }
})
```

The examples in this chapter use a `post` in `createApi`, besides the `get` from [chapter 4](04-thunks-api.md#http-client-via-extraargument). The full `createApi`, with `post` and token refresh, is in [chapter 10](10-token-refresh.md#1-the-sdk-client-receives-the-token-functions).

`sdk/src/ducks/session/session.slice.ts`:

```ts
import { createSlice } from '@reduxjs/toolkit'

import { loggedIn, loggedOut } from './session.actions'
import { loadProfile } from './session.thunks'
import type { SessionState } from './session.types'

const initialState: SessionState = { profile: null, status: 'idle' }

export const sessionSlice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadProfile.pending, state => { state.status = 'loading' })
      .addCase(loadProfile.fulfilled, (state, action) => {
        state.profile = action.payload
        state.status = 'success'
      })
      .addCase(loadProfile.rejected, state => { state.status = 'error' })
      .addCase(loggedIn, (state, action) => {
        state.profile = action.payload
        state.status = 'success'
      })
      .addCase(loggedOut, () => initialState)
  },
  initialState,
  name: 'session',
  reducers: {},
  selectors: {
    selectIsLoggedIn: state => state.profile !== null,
    selectProfile: state => state.profile,
    selectSessionStatus: state => state.status
  }
})

export const { selectIsLoggedIn, selectProfile, selectSessionStatus } = sessionSlice.selectors
```

`sdk/src/index.ts`:

```ts
export {
  loadProfile,
  loggedIn,
  loggedOut,
  logout,
  selectIsLoggedIn,
  selectProfile,
  selectSessionStatus
} from './ducks/session'
```

Three decisions here:

**Why separate the fact (`loggedOut`) from the process (`logout`)?**

- The `logout` thunk is the **request**: call the server. It can fail (no internet, token already expired).
- The `loggedOut` action is the **fact**: the session is over. It is what the slices react to.
- `finally` guarantees the fact even if the request fails. The user tapped Log out; they have to be logged out, with or without the server.
- Other paths also end the session: the server answers 401, the token expires. They dispatch the same `loggedOut`, and every slice that already handles logout handles those cases for free.

**Why `createAction` in its own file, and not a slice reducer?** The slice imports `loadProfile` from the thunks file (for `extraReducers`). If the thunk imported the action from the slice, the two files would import each other. With the actions in their own file, the slice and the thunks import from `session.actions.ts`, and there is no cycle.

**Why `loggedIn` too?** Login is done by `auth` (next section), but the result goes into the global session. `auth` needs an SDK action to write there, and this is it.

### 2. `home` just dispatches

`mini-app-home/src/screens/HomeScreen.tsx`:

```tsx
import { Button, Text, View } from 'react-native'

import { logout, selectProfile, useAppDispatch, useAppSelector } from '@my-org/sdk'

export const HomeScreen = () => {
  const dispatch = useAppDispatch()
  const profile = useAppSelector(selectProfile)

  return (
    <View>
      <Text>Hi, {profile?.name}!</Text>
      <Button onPress={() => dispatch(logout())} title="Log out" />
    </View>
  )
}
```

**Why yes:** `home` imports only from the SDK. It does not know who reacts to logout, and it does not need to. If tomorrow a new mini app also clears data on logout, `home` does not change.

### 3. `auth` writes to the global session

`mini-app-auth/src/ducks/login/login.thunks.ts`:

```ts
import { createAppThunk, loggedIn, type Profile } from '@my-org/sdk'

import type { Credentials } from './login.types'

export const submitLogin = createAppThunk('auth/login/submit', async (credentials: Credentials, { dispatch, extra }) => {
  const profile = await extra.api.post<Profile>('/login', credentials)

  dispatch(loggedIn(profile))
})
```

The `submitLogin` thunk lives in `auth`, because only it calls the login endpoint (the rule from [chapter 4](04-thunks-api.md#mini-app-api)). The `auth/login` slice keeps the screen state: `pending`, error, attempts. The result, the profile, goes into the SDK session through `loggedIn`.

**Why yes:** each one keeps what is theirs. `auth` owns the form; the SDK owns the session.

**Why not move `submitLogin` to the SDK too:** nobody but `auth` logs in. An endpoint used by a single mini app stays in it, and changing that endpoint does not require bumping the `runtimeVersion`.

### 4. Each mini app clears its own state

`mini-app-cards/src/ducks/cards/cards.slice.ts` (the slice from [chapter 3](03-store-rtk-duck.md#the-mini-app-injects-its-own-slice), with one more line):

```ts
import { loggedOut, rootReducer } from '@my-org/sdk'

const slice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadCards.pending, state => { state.status = 'loading' })
      // ... fulfilled and rejected as before
      .addCase(loggedOut, () => initialState)
  },
  // ...
})
```

The same goes for the `auth/login` slice and for any slice with user data.

**Why yes:**

- Every action goes through every injected slice. `loggedOut` reaches `cards` without anyone having to call `cards`.
- The one who knows what to clear is the slice owner. Only `cards` knows that the card list belongs to the user and that a cache of card brands does not.
- Without it, user B logs in on the same device and sees user A's cards until the list reloads.

**What if `cards` has not loaded yet?** Then its slice is not in the store, and there is nothing to clear. The reducer only needs to exist when the state exists, and both arrive together, in `injectInto`.

#### Why not reset the whole store

You can wrap the root reducer and return `undefined` on logout, which resets every slice at once:

```ts
// ❌ as the default: on logout, every slice goes back to its initialState
const appReducer = (state: RootState | undefined, action: Action) => {
  if (loggedOut.match(action)) {
    return rootReducer(undefined, action)
  }

  return rootReducer(state, action)
}
```

| | Each slice handles `loggedOut` | Reset the whole store |
|---|---|---|
| Who decides what gets cleared | The slice owner | The SDK, for everyone |
| Preferences, language, theme | Stay (the slice does not handle `loggedOut`) | Gone |
| Mini app that needs to keep something | Does not handle it, or handles only part | No way to |
| Seeing in the code what happens on logout | One line in each slice | Hidden in the root reducer |

The full reset looks safer because nobody forgets. But it wipes things that should stay and takes the decision away from whoever knows the data. To avoid forgetting, use the checklist in [chapter 11](11-rules-checklist.md).

### 5. The host switches screens on its own

Nobody calls `navigate('Login')` after logout. The host looks at the session and renders what matches.

`host/src/navigation/RootNavigator.tsx`:

```tsx
import { NavigationContainer } from '@react-navigation/native'

import { selectIsLoggedIn, useAppSelector } from '@my-org/sdk'

import { AuthTab } from '../remotes/AuthTab'
import { MainTabs } from './MainTabs'

export const RootNavigator = () => {
  const isLoggedIn = useAppSelector(selectIsLoggedIn)

  return <NavigationContainer>{isLoggedIn ? <MainTabs /> : <AuthTab />}</NavigationContainer>
}
```

`AuthTab` loads `auth/App` the same way as the `CardsTab` from [chapter 1](01-architecture.md#the-host-loads-it-with-import), with `lazy`, `Suspense` and `ErrorBoundary`. `MainTabs` is the tab navigator from chapter 1.

**Why yes:**

- `home` does not need to know the login screen, which belongs to `auth`.
- Swapping the tree unmounts the tabs. When the next user logs in, each screen mounts again and loads its own data.
- It is the authentication flow pattern the React Navigation docs recommend: different screens depending on the state, not a `navigate` after logout.

### 6. Side effects: listener middleware

A reducer only changes state. Some logout work is not state: deleting the token from the Keychain/Keystore, clearing a disk cache, sending an analytics event. For that, Redux Toolkit has the **listener middleware**: it runs a function when an action goes through.

`sdk/src/store/listenerMiddleware.ts`:

```ts
import { createListenerMiddleware } from '@reduxjs/toolkit'

// A single instance, at module level: the host and the mini apps subscribe to it.
export const listenerMiddleware = createListenerMiddleware()
```

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { listenerMiddleware } from './listenerMiddleware'
import { rootReducer } from './rootReducer'

export const createAppStore = ({ api }: { api: Api }) => {
  return configureStore({
    middleware: getDefault => getDefault({ thunk: { extraArgument: { api } } }).prepend(listenerMiddleware.middleware),
    reducer: rootReducer
  })
}
```

`sdk/src/index.ts`:

```ts
export { listenerMiddleware } from './store/listenerMiddleware'
```

**Why a module-level instance, and not inside the factory?** So any package can subscribe with `listenerMiddleware.startListening` at the top of a file, with no component and no `dispatch`. Since the SDK is a singleton, the host and the mini apps talk to the same instance, the one installed in the store.

**What about the rule "the SDK exports factories, not instances"?** It still holds for the store and the HTTP client, which keep data. `listenerMiddleware` is the exception: it only keeps the list of who wants to hear what. The cost shows up in tests: listeners registered on import apply to every store created in the same test file. If a test needs to start from scratch, use `jest.isolateModules`.

#### The required effect stays in the host

`host/src/App.tsx`:

```tsx
import { createApi, createAppStore, listenerMiddleware, loggedOut } from '@my-org/sdk'

import { clearCredentials } from './auth/credentials'

const store = createAppStore({ api: createApi('https://api.example.com') })

listenerMiddleware.startListening({
  actionCreator: loggedOut,
  effect: async () => {
    await clearCredentials()
  }
})
```

`clearCredentials` is the host function that deletes the token from the Keychain/Keystore. The whole module is in [chapter 10](10-token-refresh.md#3-the-host-connects-the-client-to-the-keychain-and-to-loggedout).

**Why in the host:** the Keychain is native, and native belongs to the host (rule 1 in [chapter 11](11-rules-checklist.md)). And the host is always loaded. An effect that **has** to happen on every logout cannot depend on a mini app being in memory.

#### The optional effect can stay in the mini app

`mini-app-cards/src/ducks/cards/cards.listeners.ts`:

```ts
import { listenerMiddleware, loggedOut } from '@my-org/sdk'

import { clearCardImagesCache } from '../../cache/cardImages'

listenerMiddleware.startListening({
  actionCreator: loggedOut,
  effect: clearCardImagesCache
})
```

`mini-app-cards/src/ducks/cards/index.ts`:

```ts
import './cards.listeners' // subscribes when the duck loads

export { loadCards } from './cards.thunks'
export { reset, selectCards, selectError, selectStatus } from './cards.slice'
export type { Card } from './cards.types'
```

**Why at the top of the file, and not in a component:** the subscription happens once, when the mini app duck loads, together with the slice `injectInto`. It does not depend on a screen being mounted and does not repeat when the tab mounts again.

**The limit:** the listener only exists after the mini app was downloaded. If the user never opened `cards`, the cache was never created either, and there is nothing to clear. If the effect has to run regardless, it is not optional: it goes to the host.

## From tapping Log out to the login screen

Putting the pieces together, this is what happens when the user taps Log out:

1. `home` dispatches `logout()`.
2. The thunk calls `/logout` and, in `finally`, dispatches `loggedOut`.
3. The `session` slice goes back to `profile: null`. Each mini app that handles `loggedOut` resets its own slice.
4. The host listener deletes the token from the Keychain.
5. In `RootNavigator`, `useAppSelector(selectIsLoggedIn)` changes from `true` to `false`, and the component renders again.
6. Now `isLoggedIn ? <MainTabs /> : <AuthTab />` picks `AuthTab`. The tabs unmount, and `auth` loads.

Nobody called `navigate('Login')`. It is the same mechanism as a `useAppSelector` that swaps a text on screen, applied to the whole navigation tree.

Login is the same path, in reverse: `auth` dispatches `loggedIn(profile)`, `selectIsLoggedIn` becomes `true`, and the host swaps `AuthTab` for `MainTabs`. `auth` does not know there are tabs, and `home` does not know there is a login screen.

Two things that confuse people:

- **The reset session does not cause the logout. It is the logout.** Only the `session` slice decides whether the user is logged in. The rest (Keychain, slices, screen) reacts to it.
- **Resetting the `auth` slice logs nobody out.** The `auth/login` slice only keeps the login screen state. The session is not its own; it writes to it through the SDK `loggedIn` action.

## What changed? Do you need to bump the `runtimeVersion`?

| Change | Bump? | Why |
|---|---|---|
| Create `loggedIn`, `loggedOut`, `logout`, `selectIsLoggedIn` and `listenerMiddleware` in the SDK | **Yes** | New SDK export ([chapter 5](05-versions.md#when-to-bump)) |
| Add the listener middleware to `createAppStore` | **Yes** | Changes the store the APK creates |
| Move the session from the `auth/session` slice to the SDK `session` | **Yes** | Changes the root store shape |
| A mini app starts handling `loggedOut` in its own slice | No | The SDK already exports the action |
| `home` starts dispatching `logout` | No | The SDK already exports the thunk |
| Change the login endpoint in `submitLogin` | No | It is an `auth` endpoint |

If the session already lived in `auth`, the change ships with a new `runtimeVersion`: the SDK gains the session, the `auth` in the new folder no longer has the `auth/session` slice, and the `home` in the new folder imports `logout` from the SDK. The old APK keeps reading the old folder, with the old arrangement, until it goes out of circulation.

## Test

As in [chapter 4](04-thunks-api.md#testing-the-thunk), a new store per test:

```ts
import { createAppStore, loggedIn, loggedOut, selectIsLoggedIn } from '@my-org/sdk'

import { loadCards, selectCards } from '../ducks/cards'

const api = { get: jest.fn().mockResolvedValue([{ id: '1' }]), post: jest.fn() }
const store = createAppStore({ api })

store.dispatch(loggedIn({ id: '1', name: 'Ana' }))
await store.dispatch(loadCards())

store.dispatch(loggedOut())

expect(selectIsLoggedIn(store.getState())).toBe(false)
expect(selectCards(store.getState())).toEqual([])
```

The test calls neither `home` nor `auth`. It checks the contract: after `loggedOut`, no user data stays in the store.

## Rule of thumb for other cases

Logout is one example. The same paths work for other conversations between mini apps:

| A mini app wants to... | Path | Example |
|---|---|---|
| Announce that something happened | Action in the SDK; whoever cares handles it in their own slice | Logout, account switch, language change |
| Read data from another one | The data is global: duck and selector in the SDK | `home` shows the bill total from `cards` |
| Trigger an effect that is not state | Listener registered by whoever does the effect | Clear a cache, analytics |
| Announce something that is only its own, for whoever wants to hear | Direct contract: the event documented by the mini app itself ([chapter 9](09-direct-contracts.md)) | A announces that a price changed |
| Open another one's screen | Host navigation, with route names exported by the SDK | `home` opens the cards tab |

In the last row, the mini app calls `navigation.navigate(routes.cards)`, with `routes` coming from the SDK. React Navigation bubbles the action up to the host navigator, which is the one that has the route.

And what never changes: **a mini app imports only from the SDK.** If the communication seems to require importing another mini app, the question is "what here is global?". If the answer is "nothing", it is a direct contract ([chapter 9](09-direct-contracts.md)). If it is "this part", it goes into the SDK.

## Summary

| Option | Works today? | Why not / why yes |
|---|---|---|
| Import the `auth` duck | In the monorepo, yes | Two copies of the slice, breaks on the next `auth` deploy |
| Expose the duck through Module Federation | With internet, yes | Logout depends on the CDN; contract without a version |
| Dispatch by the `type` string | If `auth` has loaded | Invisible contract, no types |
| Event emitter | If `auth` has loaded | Second channel outside the store and the tests |
| Callback from the host | Yes | The host starts importing from a mini app |
| **Session in the SDK + `loggedOut` + each slice clears its own** | **Yes** | **Typed, versioned contract; nobody knows anybody** |
