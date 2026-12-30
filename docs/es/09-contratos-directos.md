# 9. Contratos directos entre mini apps

En el [capítulo 8](08-comunicacion-entre-mini-apps.md), el contrato del logout vive en el SDK, porque la sesión es de todos. Pero no todo aviso es así. A veces una mini app solo quiere decir "esto pasó aquí; quien quiera, que escuche". Este capítulo muestra ese caso: **una mini app hablando con otra sin que el SDK sepa del tema**.

## El caso

Dos mini apps:

- **`catalog`**: la vitrina de productos. Cuando cambia un precio, avisa.
- **`cart`**: el carrito. Cuando oye el aviso, actualiza el precio del ítem y recalcula el envío.

La documentación de `catalog` dice:

> **Eventos que disparo**
>
> | Evento | Cuándo | `payload` |
> |---|---|---|
> | `catalog/NEW_PRICE` | Después de que cambia el precio de un producto | `{ productId: string, price: number }` |
>
> ¿Quieres saber cuándo cambia un precio? Escucha `catalog/NEW_PRICE`.

Nadie más necesita saberlo. El SDK y el host no conocen el `catalog/NEW_PRICE`. `cart` escucha porque quiere; una mini app a la que no le importan los precios ni se entera de que el evento existe.

## ¿Contrato en el SDK o contrato directo?

| | Contrato en el SDK ([capítulo 8](08-comunicacion-entre-mini-apps.md)) | Contrato directo (este capítulo) |
|---|---|---|
| Ejemplo | `loggedOut` | `catalog/NEW_PRICE` |
| De quién es | De todos: el dato es global | De la mini app que dispara |
| Dónde está escrito | En el código del SDK, con tipos | En la documentación de la mini app que dispara |
| Quién necesita oírlo | Muchos paquetes, a veces de forma obligatoria | Quien quiera; quien no, lo ignora |
| Si alguien pierde el aviso | Puede quedar con un dato equivocado: el contrato tiene que estar garantizado | No pasa nada: quien no estaba no lo necesitaba |
| Cambiarlo pide `runtimeVersion` | Sí | No: basta con publicar las mini apps |
| Quién garantiza que no se rompa | El `runtimeVersion` | El equipo de la mini app que dispara |

La regla práctica: **si el tema es de todos, el contrato va al SDK. Si el tema es de una mini app, y las otras solo escuchan si quieren, es un contrato directo.**

## Qué vive dónde

| Paquete | Qué tiene | ¿Sabe del `catalog/NEW_PRICE`? |
|---|---|---|
| SDK | La instancia del `listenerMiddleware`, instalada en el `createAppStore` ([capítulo 8](08-comunicacion-entre-mini-apps.md#6-efectos-secundarios-listener-middleware)) | No |
| Host | Llama al `createAppStore`, como siempre | No |
| `catalog` | El `createAction` del evento y el `dispatch` | Sí: es quien dispara |
| `cart` | Un `addCase` y un `startListening` con el string del evento | Sí: es quien escucha |

El SDK participa solo como el **canal**: la store y el listener middleware, que ya existen para cualquier action. No guarda nada sobre el evento.

## `catalog` dispara

La action vive **dentro de `catalog`**. Ningún otro paquete importa ese archivo: lo que los demás conocen es el string y el formato que promete la documentación.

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

  dispatch(newPrice(input)) // el aviso
})
```

**Por qué un `dispatch`:** en Redux, disparar un evento **es** despachar una action. Es la única puerta de entrada de la store, y por eso el evento pasa por todos los reducers y listeners, y aparece en Redux DevTools.

**Por qué un `createAction` dentro de `catalog`:** le da tipos al propio `catalog` y deja el nombre del evento escrito en un solo lugar. Para los demás no cambia nada: lo que vale es el string.

**Por qué el evento es un aviso, y no una orden:** `catalog` dice "el precio cambió", y no "carrito, recalcula el envío". No sabe quién escucha ni qué hace cada uno. Una mini app nueva puede empezar a escuchar sin que `catalog` cambie una línea.

## `cart` escucha

`cart` escribe, una sola vez, el formato que promete la documentación de `catalog`:

`mini-app-cart/src/ducks/cart/cart.events.ts`:

```ts
// Lo que la documentación de catalog promete para catalog/NEW_PRICE.
export const NEW_PRICE = 'catalog/NEW_PRICE'

export type NewPrice = { productId: string; price: number }
```

### Para cambiar su propio estado: `addCase`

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

**Por qué sí:** el reducer de `cart` recibe toda action de la store. El `addCase` con el string atrapa la de `catalog`. No hace falta suscripción, componente ni `dispatch`.

### Para ejecutar algo: `startListening`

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
import './cart.listeners' // se suscribe cuando el duck carga

export { addItem, selectCartItems } from './cart.slice'
```

**Por qué sí:** la suscripción está al inicio del archivo y pasa una sola vez, cuando el duck de `cart` se carga. No depende de que una pantalla esté montada.

**Por qué aparece un `dispatch` aquí:** no es la suscripción. Es `cart` despachando su **propio** thunk, que es el "ejecutar algo". Si el efecto fuera borrar un caché o enviar un analytics, no habría ningún `dispatch`.

### Qué pasa en runtime

```
catalog: dispatch(newPrice({ productId, price }))
  └─ listenerMiddleware (SDK) lo deja pasar
       ├─ reducers: el addCase de cart actualiza el precio del ítem
       └─ después, el startListening de cart corre el effect → recalculateShipping
```

## Por qué esto no es la opción 3 del capítulo 8

El [capítulo 8](08-comunicacion-entre-mini-apps.md#3-despachar-la-action-por-el-nombre) marca con ❌ que `home` despache `'auth/session/logout'` por el string. La mecánica es la misma de aquí. La diferencia está en lo que el string lleva:

| | El `logout` por el string (❌) | El `catalog/NEW_PRICE` (✅) |
|---|---|---|
| Qué es | Una orden para cambiar la sesión de todos | Un aviso de algo que pasó en `catalog` |
| Está escrito | En ningún lado | En la documentación de `catalog` |
| Quién es el dueño | `auth`, que ni sabía que `home` dependía de él | `catalog`, que publicó el evento a propósito |
| Si nadie escucha | El botón Salir no hace nada | No pasa nada malo: escuchar es opcional |

## Versión: sin `runtimeVersion`, el cuidado es del dueño

`catalog` y `cart` publican en el CDN cuando quieren, y el `runtimeVersion` no cubre este contrato. Así que un `catalog` nuevo puede correr con un `cart` viejo. El equipo de `catalog` lo cuida con las mismas reglas de una API pública:

| Cambio en el evento | ¿Se puede? | Cómo |
|---|---|---|
| Agregar un campo al `payload` | Sí | Quien no lo usa, lo ignora |
| Renombrar el evento o un campo | Con cuidado | Disparar el viejo **y** el nuevo por un tiempo, y avisarlo en la documentación |
| Quitar el evento o un campo | Con cuidado | Marcarlo como obsoleto en la documentación antes, y solo quitarlo cuando nadie más escuche |

## Los límites

**`cart` solo oye después de cargarse.** El `addCase` y el `startListening` empiezan a existir cuando el duck de `cart` se descarga. Un `catalog/NEW_PRICE` disparado antes de eso, `cart` no lo oye. Para un aviso opcional, no pasa nada: cuando `cart` carga, busca los precios actuales. Si `cart` necesita saber el precio aunque abra después, el precio no es un evento, es un **estado**, y tiene que vivir donde `cart` pueda leerlo.

**El `payload` llega sin tipos.** TypeScript no conoce el formato de una action que llegó de otro paquete por el string. Por eso `cart` escribe el `NewPrice` una sola vez, copiando lo que promete la documentación de `catalog`.

**Pon el nombre del dueño en el evento.** `catalog/NEW_PRICE`, y no solo `NEW_PRICE`. Queda claro de quién es el evento, y dos mini apps no crean el mismo nombre por accidente. Es la misma regla de los nombres de slice del [capítulo 3](03-store-rtk-duck.md#nombres-de-slice).

## Prueba

La prueba de `cart` no necesita a `catalog`. Despacha el evento como lo describe la documentación de `catalog`:

```ts
import { createAppStore } from '@my-org/sdk'

import { addItem, selectCartItems } from '../ducks/cart' // el import también registra el listener

const api = { get: jest.fn(), post: jest.fn() }
const store = createAppStore({ api })

store.dispatch(addItem({ price: 1000, productId: 'abc' }))
store.dispatch({ type: 'catalog/NEW_PRICE', payload: { price: 1990, productId: 'abc' } })

expect(selectCartItems(store.getState())[0].price).toBe(1990)
```

Si esta prueba pasa, `cart` cumple su parte del contrato. Si `catalog` cambia el evento sin avisar, la que está mal es su documentación, y no la prueba de `cart`.

## Resumen

| Pregunta | Respuesta |
|---|---|
| ¿El SDK sabe del evento? | No. Solo entrega la store y el `listenerMiddleware` |
| Quién dispara | El dueño del tema, con `dispatch`, y documenta el evento |
| Quién escucha | Quien quiera: `addCase` para cambiar su propio estado, `startListening` para ejecutar algo |
| Dónde va la suscripción | Al inicio de un archivo del duck, nunca en un componente |
| Quién garantiza que no se rompa | El equipo de quien dispara, como en una API pública |
| Cuándo no usarlo | Cuando el tema es de todos, o cuando perder el aviso deja a alguien con un dato equivocado: ahí el contrato va al SDK |
