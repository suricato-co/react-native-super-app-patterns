# 9. Direct contracts between mini apps

In [chapter 8](08-mini-app-communication.md), the logout contract lives in the SDK, because the session belongs to everyone. But not every announcement is like that. Sometimes a mini app just wants to say "this happened here; whoever wants to, listen". This chapter covers that case: **one mini app talking to another without the SDK knowing what it is about**.

## The case

Two mini apps:

- **`catalog`**: the product showcase. When a price changes, it announces it.
- **`cart`**: the shopping cart. When it hears the announcement, it updates the item price and recalculates shipping.

The `catalog` docs say:

> **Events I dispatch**
>
> | Event | When | `payload` |
> |---|---|---|
> | `catalog/NEW_PRICE` | After a product price changes | `{ productId: string, price: number }` |
>
> Want to know when a price changes? Listen to `catalog/NEW_PRICE`.

Nobody else needs to know about it. The SDK and the host do not know `catalog/NEW_PRICE`. `cart` listens because it wants to; a mini app that does not care about prices never even finds out the event exists.

## Contract in the SDK or direct contract?

| | Contract in the SDK ([chapter 8](08-mini-app-communication.md)) | Direct contract (this chapter) |
|---|---|---|
| Example | `loggedOut` | `catalog/NEW_PRICE` |
| Who owns it | Everyone: the data is global | The mini app that dispatches |
| Where it is written | In the SDK code, with types | In the docs of the mini app that dispatches |
| Who needs to hear it | Many packages, sometimes mandatorily | Whoever wants to; whoever does not, ignores it |
| If someone misses it | They may end up with wrong data: the contract must be guaranteed | Fine: whoever was not there did not need it |
| Changing it needs a `runtimeVersion` | Yes | No: just publish the mini apps |
| Who makes sure it does not break | The `runtimeVersion` | The team of the mini app that dispatches |

Rule of thumb: **if the subject belongs to everyone, the contract goes into the SDK. If the subject belongs to one mini app, and the others only listen if they want to, it is a direct contract.**

## What lives where

| Package | What it has | Knows about `catalog/NEW_PRICE`? |
|---|---|---|
| SDK | The `listenerMiddleware` instance, installed in `createAppStore` ([chapter 8](08-mini-app-communication.md#6-side-effects-listener-middleware)) | No |
| Host | Calls `createAppStore`, as always | No |
| `catalog` | The event `createAction` and the `dispatch` | Yes: it dispatches |
| `cart` | An `addCase` and a `startListening` with the event string | Yes: it listens |

The SDK takes part only as the **channel**: the store and the listener middleware, which already exist for any action. It keeps nothing about the event.

## `catalog` dispatches

The action lives **inside `catalog`**. No other package imports that file: what the others know is the string and the shape the docs promise.

`mini-app-catalog/src/ducks/prices/prices.actions.ts`:

```ts
import { createAction } from '@reduxjs/toolkit'

export const newPrice = createAction<{ productId: string; price: number }>('catalog/NEW_PRICE')
```

`mini-app-catalog/src/ducks/prices/prices.thunks.ts`:

```ts
import { createAppThunk } from '@my-org/sdk'

import { newPrice } from './prices.actions'

export const updatePrice = createAppThunk('catalog/prices/update', async (input: { productId: string; price: number }, { dispatch, extra }) => {
  await extra.api.post('/prices', input)

  dispatch(newPrice(input)) // the announcement
})
```

**Why a `dispatch`:** in Redux, firing an event **is** dispatching an action. It is the store's only entrance, which is why the event goes through every reducer and listener, and shows up in Redux DevTools.

**Why a `createAction` inside `catalog`:** it gives `catalog` its own types and keeps the event name written in one place. For the others, nothing changes: what counts is the string.

**Why the event is an announcement, not an order:** `catalog` says "the price changed", not "cart, recalculate shipping". It does not know who listens or what each one does. A new mini app can start listening without `catalog` changing a line.

## `cart` listens

`cart` writes, once, the shape the `catalog` docs promise:

`mini-app-cart/src/ducks/cart/cart.events.ts`:

```ts
// What the catalog docs promise for catalog/NEW_PRICE.
export const NEW_PRICE = 'catalog/NEW_PRICE'

export type NewPrice = { productId: string; price: number }
```

### To change its own state: `addCase`

`mini-app-cart/src/ducks/cart/cart.slice.ts`:

```ts
import { createSlice, type PayloadAction } from '@reduxjs/toolkit'

import { NEW_PRICE, type NewPrice } from './cart.events'

const slice = createSlice({
  extraReducers: builder => {
    builder.addCase(NEW_PRICE, (state, action: PayloadAction<NewPrice>) => {
      const item = state.items.find(item => item.productId === action.payload.productId)

      if (item) {
        item.price = action.payload.price
      }
    })
  },
  // ...
})
```

**Why yes:** the `cart` reducer receives every action in the store. The `addCase` with the string catches the `catalog` one. No subscription, no component and no `dispatch` needed.

### To run something: `startListening`

`mini-app-cart/src/ducks/cart/cart.listeners.ts`:

```ts
import { listenerMiddleware } from '@my-org/sdk'

import { NEW_PRICE, type NewPrice } from './cart.events'
import { recalculateShipping } from './cart.thunks'

listenerMiddleware.startListening({
  type: NEW_PRICE,
  effect: async (action, listenerApi) => {
    const { productId } = action.payload as NewPrice

    await listenerApi.dispatch(recalculateShipping(productId))
  }
})
```

`mini-app-cart/src/ducks/cart/index.ts`:

```ts
import './cart.listeners' // subscribes when the duck loads

export { addItem, selectCartItems } from './cart.slice'
```

**Why yes:** the subscription sits at the top of the file and happens once, when the `cart` duck loads. It does not depend on a screen being mounted.

**Why a `dispatch` shows up here:** it is not the subscription. It is `cart` dispatching its **own** thunk, which is the "run something". If the effect were clearing a cache or sending an analytics event, there would be no `dispatch` at all.

### What happens at runtime

```
catalog: dispatch(newPrice({ productId, price }))
  └─ listenerMiddleware (SDK) lets it through
       ├─ reducers: the cart addCase updates the item price
       └─ then, the cart startListening runs the effect → recalculateShipping
```

## Why this is not option 3 from chapter 8

[Chapter 8](08-mini-app-communication.md#3-dispatch-the-action-by-name) marks with ❌ `home` dispatching `'auth/session/logout'` by string. The mechanism is the same as here. The difference is in what the string carries:

| | `logout` by string (❌) | `catalog/NEW_PRICE` (✅) |
|---|---|---|
| What it is | An order to change everyone's session | An announcement of something that happened in `catalog` |
| Written down | Nowhere | In the `catalog` docs |
| Who owns it | `auth`, which did not even know `home` depended on it | `catalog`, which published the event on purpose |
| If nobody listens | The Log out button does nothing | Nothing goes wrong: listening is optional |

## Versions: no `runtimeVersion`, the owner takes care

`catalog` and `cart` publish to the CDN whenever they want, and the `runtimeVersion` does not cover this contract. So a new `catalog` can run with an old `cart`. The `catalog` team handles it with the same rules as a public API:

| Change to the event | Allowed? | How |
|---|---|---|
| Add a field to the `payload` | Yes | Whoever does not use it, ignores it |
| Rename the event or a field | Carefully | Dispatch the old **and** the new one for a while, and say so in the docs |
| Remove the event or a field | Carefully | Mark it as deprecated in the docs first, and only remove it when nobody listens anymore |

## The limits

**`cart` only hears it after it loads.** The `addCase` and the `startListening` start to exist when the `cart` duck is downloaded. A `catalog/NEW_PRICE` dispatched before that is not heard by `cart`. For an optional announcement, that is fine: when `cart` loads, it fetches the current prices. If `cart` needs to know the price even when it opens later, the price is not an event, it is **state**, and it has to live where `cart` can read it.

**The `payload` arrives without types.** TypeScript does not know the shape of an action that came from another package by string. That is why `cart` writes `NewPrice` once, copying what the `catalog` docs promise.

**Put the owner's name in the event.** `catalog/NEW_PRICE`, not just `NEW_PRICE`. It is clear who owns the event, and two mini apps do not create the same name by accident. It is the same rule as slice names in [chapter 3](03-store-rtk-duck.md#slice-names).

## Test

The `cart` test does not need `catalog`. It dispatches the event the way the `catalog` docs describe it:

```ts
import { createAppStore } from '@my-org/sdk'

import { addItem, selectCartItems } from '../ducks/cart' // the import also registers the listener

const api = { get: jest.fn(), post: jest.fn() }
const store = createAppStore({ api })

store.dispatch(addItem({ price: 1000, productId: 'abc' }))
store.dispatch({ type: 'catalog/NEW_PRICE', payload: { price: 1990, productId: 'abc' } })

expect(selectCartItems(store.getState())[0].price).toBe(1990)
```

If this test passes, `cart` keeps its side of the contract. If `catalog` changes the event without warning, it is its docs that are wrong, not the `cart` test.

## Summary

| Question | Answer |
|---|---|
| Does the SDK know about the event? | No. It only provides the store and `listenerMiddleware` |
| Who dispatches | The owner of the subject, with `dispatch`, and it documents the event |
| Who listens | Whoever wants to: `addCase` to change its own state, `startListening` to run something |
| Where the subscription lives | At the top of a duck file, never in a component |
| Who makes sure it does not break | The team that dispatches, like a public API |
| When not to use it | When the subject belongs to everyone, or when missing the announcement leaves someone with wrong data: then the contract goes into the SDK |
