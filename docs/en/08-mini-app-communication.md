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

The examples in this chapter use a `post` in `createApi`, besides the `get` from [chapter 4](04-thunks-api.md#http-client-via-extraargument). The full `createApi`, with `post` and token refresh, is in [chapter 9](09-token-refresh.md#1-the-sdk-client-receives-the-token-functions).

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

The full reset looks safer because nobody forgets. But it wipes things that should stay and takes the decision away from whoever knows the data. To avoid forgetting, use the checklist in [chapter 10](10-rules-checklist.md).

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

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore, createListenerMiddleware } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { rootReducer } from './rootReducer'

export const createAppStore = ({ api }: { api: Api }) => {
  // Created inside the factory: one instance per store, like the store itself.
  const listener = createListenerMiddleware()

  return configureStore({
    middleware: getDefault => getDefault({ thunk: { extraArgument: { api } } }).prepend(listener.middleware),
    reducer: rootReducer
  })
}
```

`sdk/src/store/addAppListener.ts`:

```ts
import { addListener } from '@reduxjs/toolkit'

import type { AppDispatch, RootState } from './createAppStore'

export const addAppListener = addListener.withTypes<RootState, AppDispatch>()
```

**Why is the middleware created inside the factory?** For the same reason as the store ([chapter 3](03-store-rtk-duck.md#the-store-lives-in-the-sdk-and-accepts-injected-slices)): a module-level instance would be shared between test stores, and duplicated if the SDK were evaluated twice.

**Why `addListener` instead of `listener.startListening`?** `startListening` needs the middleware instance, which is locked inside the factory. `addListener` is an action: whoever has `dispatch` registers a listener. The host and the mini apps have `dispatch`, and only that.

#### The required effect stays in the host

`host/src/App.tsx`:

```tsx
import { addAppListener, createApi, createAppStore, loggedOut } from '@my-org/sdk'

import { clearCredentials } from './auth/credentials'

const store = createAppStore({ api: createApi('https://api.example.com') })

store.dispatch(
  addAppListener({
    actionCreator: loggedOut,
    effect: async () => {
      await clearCredentials()
    }
  })
)
```

`clearCredentials` is the host function that deletes the token from the Keychain/Keystore. The whole module is in [chapter 9](09-token-refresh.md#3-the-host-connects-the-client-to-the-keychain-and-to-loggedout).

**Why in the host:** the Keychain is native, and native belongs to the host (rule 1 in [chapter 10](10-rules-checklist.md)). And the host is always loaded. An effect that **has** to happen on every logout cannot depend on a mini app being in memory.

#### The optional effect can stay in the mini app

`mini-app-cards/src/App.tsx`:

```tsx
import { useEffect } from 'react'

import { addAppListener, loggedOut, useAppDispatch } from '@my-org/sdk'

import { clearCardImagesCache } from './cache/cardImages'
import { CardsScreen } from './screens/CardsScreen'

const App = () => {
  const dispatch = useAppDispatch()

  useEffect(() => {
    // dispatch returns the function that removes the listener.
    return dispatch(addAppListener({ actionCreator: loggedOut, effect: clearCardImagesCache }))
  }, [dispatch])

  return <CardsScreen />
}

export default App
```

**Why in `useEffect`:** the mini app does not have the store instance, only the `dispatch` from context. And `useEffect` removes the listener when the mini app unmounts, so it is not duplicated each time the tab mounts.

**The limit:** the listener only exists after the user opened the tab. If they never opened `cards`, the cache was never created either, and there is nothing to clear. If the effect has to run regardless, it is not optional: it goes to the host.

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

## Who hears what: events, state and the Redux tools

Several pieces have shown up so far: action, `addCase`, thunk, listener, selector. This section puts them together and answers two questions: **what each one is for** and **why a mini app cannot hear another one**.

### A comparison: the apartment building

Think of the app as an apartment building:

| In the building | In the app | On logout |
|---|---|---|
| The building itself: front desk, elevator, power | The **host** | Creates the store, has the Keychain |
| The house rules, with the list of announcements that exist | The **SDK** | Defines the `loggedOut` announcement |
| The apartments | The **mini apps** | `home`, `auth`, `cards` |
| An announcement on the speaker: it plays once, whoever is home hears it | An **action** | "The resident left" (`loggedOut`) |
| The notice board at the front desk: shows how things are now | The **state** | `profile: null` |
| Each apartment tidies up its own place when it hears the announcement | A **reducer** (`addCase`) | `cards` empties the list |
| The janitor does a task when they hear an announcement | A **listener** | Delete the token from the Keychain |
| The building manager with a to-do list: calls companies, checks the board and makes the announcement at the end | A **thunk** | `logout` calls the server and dispatches `loggedOut` |
| Reading the notice board | A **selector** (`useAppSelector`) | The host sees nobody is logged in and shows the login |

Two details of the comparison hold for the rest of the section:

- **An apartment does not knock on another one's door.** It uses the speaker, and only with the announcements in the house rules.
- **Whoever arrives later did not hear the announcement, but can read the board.**

### What each piece is for

| Piece | Answers | Can | Cannot | On logout |
|---|---|---|---|---|
| **Action** | "What happened?" | Be dispatched by any package that imports from the SDK | Hold logic: it is just `{ type, payload }` | `loggedOut` |
| **Reducer** (`addCase`) | "What does **my** state look like after this?" | Compute the new state, using pure functions from the duck | Dispatch, call the API, run effects, be `async` | `cards` goes back to `initialState` |
| **Thunk** | "What to do, in what order and under what condition?" | Read the state, call the API, decide, dispatch actions | Be heard by a reducer: it is a function, not an event | `logout` |
| **Listener** | "X happened. What effect do I run?" | Run `async` effects and dispatch actions | Hear what happened before it was registered | Delete the Keychain |
| **Selector** + `useAppSelector` | "How are things now?" | Read the state and render again when it changes | Know that an event happened | `RootNavigator` shows the login |

### Why a mini app cannot hear another one

Three reasons, from the most practical to the most important:

1. **To hear an action, you have to import it, and a mini app does not import from another mini app** ([chapter 1](01-architecture.md#the-import-rule)). The `addCase(logout, ...)` in `cards` would need an `import` from `auth`. The way out of writing the `type` by hand is the invisible contract from [option 3](#3-dispatch-the-action-by-name).
2. **The other one may not even be loaded.** Mini apps are downloaded when the user opens the tab. An action defined inside `auth` only exists after `auth` is downloaded.
3. **Nobody needs to hear anybody.** Everyone talks to the same store. Whoever announces dispatches an SDK action, and whoever wants to know hears that action. Neither knows the other exists.

```
mini app home ── dispatch(logout()) ──► store ──► session reducer   (clears the profile)
                                          ├────► cards reducer     (clears the cards)
                                          ├────► host listener     (deletes the Keychain)
                                          └────► useAppSelector    (the host shows the login)
```

`home` does not know who hears. `cards` does not know who announced. Both only know the SDK. That is why, when a mini app needs to tell the others about something new, the first step is to **create the action in the SDK**. That is a new export, so it needs a new `runtimeVersion` ([chapter 5](05-versions.md#when-to-bump)).

### The thunk organizes, the reducer only tidies up

The reducer cannot dispatch or call the API, but the thunk can. The "when" and "if" rules live in the thunk:

```ts
// mini-app-cards/src/ducks/cards/cards.thunks.ts
export const blockCard = createAppThunk('cards/block', async (cardId: string, { dispatch, getState, extra }) => {
  const card = selectCardById(getState(), cardId)

  // Rule: do not block a card that is already blocked.
  if (card?.status === 'blocked') {
    return
  }

  await extra.api.post(`/cards/${cardId}/block`)

  // After blocking, reload the list.
  dispatch(loadCards())
})
```

Not every business rule goes in the thunk. It depends on the kind:

| Kind of rule | Example | Where it lives |
|---|---|---|
| Computation over the data | Sort, group, pick the highlight | Pure function in the duck, used in the reducer or in a `createSelector` ([chapter 4](04-thunks-api.md#business-rules-stay-in-the-duck)) |
| When to call, in what order, under what condition | "Do not block twice", "after blocking, reload" | Thunk |
| Effect when something happens | "On logout, clear the cache" | Listener |

#### An action is an announcement, not an order

A common mistake is the thunk going around telling each package to do its part:

```ts
// ❌ the thunk gives each one an order
export const logout = createAppThunk('session/logout', async (_: void, { dispatch }) => {
  dispatch(resetSession())
  dispatch(resetCards()) // imported from the cards mini app?
  dispatch(resetInvestments()) // and when a new mini app is born?
})
```

```ts
// ✅ the thunk makes one announcement, and each one decides what to do
export const logout = createAppThunk('session/logout', async (_: void, { dispatch, extra }) => {
  try {
    await extra.api.post('/logout')
  } finally {
    dispatch(loggedOut())
  }
})
```

**Why not the ❌ version:** the SDK would have to know every mini app, and it cannot import from them. And every new mini app would force a change to the thunk.

**Why the ✅ version:** the Redux style guide recommends modeling actions as **events** ("the user logged out"), not as **commands** ("clear the cards"). An event can be heard by as many reducers as needed. A new mini app reacts to logout with an `addCase`, without anyone touching `logout`.

### The trap: whoever arrives later misses the announcement

Imagine a `featureFlags` duck in the SDK, loaded by the host when the app opens with the `fetchFeatureFlags` thunk. It seems natural for `cards` to hear that thunk to show a "loading":

```ts
// ❌ mini-app-cards: copies another duck's "loading"
builder
  .addCase(fetchFeatureFlags.pending, state => {
    state.status = 'loading'
  })
  .addCase(fetchFeatureFlags.fulfilled, state => {
    state.status = 'idle'
  })
```

The problem shows up in the real order of things:

```
1. the app opens, and the host dispatches fetchFeatureFlags
2. pending   → the cards slice does not exist yet (nobody opened the tab)
3. the user opens the Cards tab, and the cards slice is injected
4. fulfilled → cards sees only this one, without having seen pending
```

In the building comparison: the announcement played before the resident got home. Depending on when the tab opens, `cards` shows the screen too early or stays "loading" forever. And now there are **two** "loading" values for the same thing, which will end up disagreeing.

**The right way is to read the board.** "Are the flags loading?" is a question about **now**, so the answer comes from the state:

```tsx
// ✅ mini-app-cards/src/screens/CardsScreen.tsx
import { selectFeatureFlagsStatus, useAppSelector } from '@my-org/sdk'

export const CardsScreen = () => {
  const flagsStatus = useAppSelector(selectFeatureFlagsStatus)

  if (flagsStatus !== 'success') {
    return <ActivityIndicator />
  }

  return <CardsList />
}
```

It works in any order: whether the tab opened before, during or after the load, the selector returns the real situation.

And what if `cards` needs to **do** something when the flags arrive, like loading the cards from an endpoint that depends on a flag? The trigger is still the state, in a `useEffect`:

```tsx
const flagsStatus = useAppSelector(selectFeatureFlagsStatus)
const useNewApi = useAppSelector(selectUseNewCardsApi)

useEffect(() => {
  if (flagsStatus === 'success') {
    dispatch(loadCards({ useNewApi }))
  }
}, [dispatch, flagsStatus, useNewApi])
```

**And why does `loggedOut` not fall into this trap?** Because its `addCase` only **clears its own data**. If `cards` did not exist when the logout happened, it had no data to clear either. When it is injected, it starts at `initialState`, which is the right state after a logout. Missing this announcement leaves nobody with wrong information.

### Rule of thumb

| I want to... | Tool | Example |
|---|---|---|
| Change **my** state because something happened | `addCase` of an SDK action | `loggedOut` → clear the cards |
| Know how something that is not mine **is** | SDK selector | Are the flags loading? Is the user logged in? |
| Do something because the state **is** a certain way | `useEffect` reading the selector | Flags ready → load the cards |
| Do something because an event **happened** | `addAppListener` | Logged out → clear the image cache |
| Organize calls and "when" and "if" rules | Thunk | Block the card only if it is not blocked |

To choose between `useEffect` and a listener: if the condition can be written by looking **only at the state** ("the flags are ready"), use `useEffect`. If it is "**when** X happens" ("the user just logged out"), use a listener. Looking only at the state, `profile: null` can mean "just logged out" or "never logged in". Only the event tells which.

And the rule that holds for everything: **a reducer never dispatches, never calls the API and never runs an effect.** DevTools re-runs the actions when you travel back in time, and every test creates a new store. An effect inside the reducer would run again in those cases.

## What changed? Do you need to bump the `runtimeVersion`?

| Change | Bump? | Why |
|---|---|---|
| Create `loggedIn`, `loggedOut`, `logout`, `selectIsLoggedIn` and `addAppListener` in the SDK | **Yes** | New SDK export ([chapter 5](05-versions.md#when-to-bump)) |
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
| Open another one's screen | Host navigation, with route names exported by the SDK | `home` opens the cards tab |

In the last row, the mini app calls `navigation.navigate(routes.cards)`, with `routes` coming from the SDK. React Navigation bubbles the action up to the host navigator, which is the one that has the route.

To choose between `addCase`, a listener, `useEffect` and a selector, see [Who hears what](#who-hears-what-events-state-and-the-redux-tools).

And what never changes: **a mini app imports only from the SDK.** If the communication seems to require importing another mini app, the question is "what here is global?". The answer goes into the SDK.

## Summary

| Option | Works today? | Why not / why yes |
|---|---|---|
| Import the `auth` duck | In the monorepo, yes | Two copies of the slice, breaks on the next `auth` deploy |
| Expose the duck through Module Federation | With internet, yes | Logout depends on the CDN; contract without a version |
| Dispatch by the `type` string | If `auth` has loaded | Invisible contract, no types |
| Event emitter | If `auth` has loaded | Second channel outside the store and the tests |
| Callback from the host | Yes | The host starts importing from a mini app |
| **Session in the SDK + `loggedOut` + each slice clears its own** | **Yes** | **Typed, versioned contract; nobody knows anybody** |
