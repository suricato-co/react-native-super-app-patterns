# 8. Comunicación entre mini apps

La [regla de importación](01-arquitectura.md#la-regla-de-importación) dice que una mini app nunca importa de otra. Pero, tarde o temprano, una mini app necesita que algo pase en el estado de otra. Este capítulo usa un caso concreto, el logout, para mostrar el camino correcto y por qué los caminos más obvios salen mal.

## El caso

Dos mini apps:

- **`home`**: la pantalla inicial, con un botón **Salir**.
- **`auth`**: las pantallas de login. Hoy también guarda la sesión en su propio slice, `auth/session`, con un reducer `logout`.

`mini-app-auth/src/ducks/session/session.slice.ts` (como está hoy):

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

La pregunta: **¿cómo despacha el botón de `home` el `logout` que vive en `auth`?**

Respuesta corta: no lo despacha. El `logout` no debería vivir en `auth`. El resto del capítulo explica por qué y muestra dónde vive.

## Qué no hacer

Todas las opciones de abajo "funcionan" en la primera prueba. Cada una se rompe de una forma distinta después.

### 1. Importar el duck de `auth` en `home`

```ts
// mini-app-home/src/screens/HomeScreen.tsx
import { logout } from '../../../mini-app-auth/src/ducks/session' // ❌
```

**Por qué parece correcto:** en el monorepo, compila. TypeScript hasta autocompleta el nombre.

**Por qué no:**

- Rompe la regla de importación del [capítulo 1](01-arquitectura.md#la-regla-de-importación). Con [repos separados](06-repos-separados.md), ni compila.
- El Rspack de `home` compila **una copia** del slice de `auth` dentro del bundle de `home`. Ahora hay dos slices con el nombre `auth/session`. `injectInto` se queda con el que entró primero y solo se queja en la consola en dev. En producción, nadie se entera.
- `home` queda atada al `auth` del día en que se compiló. El equipo de `auth` renombra la action o cambia el estado, publica, y el botón de `home` deja de funcionar sin ningún error de build.

### 2. Exponer el duck de `auth` por Module Federation

```js
// mini-app-auth/rspack.config.mjs
exposes: { './App': './src/App', './session': './src/ducks/session' } // ❌
```

```ts
// mini-app-home
const { logout } = await import('auth/session') // ❌
```

**Por qué parece correcto:** en el papel no rompe la regla de importación. `home` no importa código fuente de `auth`; lo carga en runtime, como hace el host.

**Por qué no:**

- Para salir, `home` necesita descargar `auth` del CDN. Sin internet, o con el CDN caído, el botón Salir no funciona. El logout es justo lo que más necesita funcionar siempre.
- El módulo expuesto se vuelve un contrato entre dos mini apps que publican por su cuenta. El `runtimeVersion` no cubre ese contrato: cubre APK + SDK ([capítulo 5](05-versiones.md)). Nada avisa cuando `auth` cambia lo que expone.
- `home` pasa a ser remote y consumidora a la vez, y cada mini app que haga lo mismo agrega otra arista al grafo de dependencias entre deploys.

### 3. Despachar la action por el nombre

```ts
dispatch({ type: 'auth/session/logout' }) // ❌
```

**Por qué parece correcto:** no importa nada. Es solo un string. Y de hecho funciona, porque el reducer de `auth` compara por `type`.

**Por qué no:**

- Es un contrato que no está escrito en ningún lado. El equipo de `auth` no sabe que `home` depende de ese string. Un rename rompe `home` en silencio.
- Sin tipos: TypeScript no revisa el `type` ni el `payload`.
- `auth` puede ni estar cargada. Con la sesión guardada, la app se abre directo en las pestañas y `auth` no se descarga. Su slice no está en la store, y la action pasa sin efecto: el botón Salir no hace nada.

De las tres, esta es la más cercana a la respuesta correcta: **una action como contrato**. Lo que falta es que el contrato viva en un lugar que todos importan y que tiene versión: el SDK.

> Esto vale para la sesión, que es estado global. Un evento que una mini app publica para quien quiera oírlo, con el nombre y el formato escritos en su documentación, es otra cosa: es el contrato directo del [capítulo 9](09-contratos-directos.md).

### 4. Un event emitter fuera de Redux

```ts
DeviceEventEmitter.emit('logout') // ❌
```

**Por qué parece correcto:** es la forma clásica de desacoplar a quien avisa de quien reacciona.

**Por qué no:**

- Crea un segundo canal de comunicación al lado de la store. Lo que pasa por él no aparece en Redux DevTools ni en las pruebas que crean la store ([capítulo 4](04-thunks-api.md#prueba-del-thunk)).
- El nombre del evento es un string sin dueño, con el mismo problema de la opción 3.
- El listener solo existe si `auth` ya cargó, y con la sesión guardada puede que ni se haya descargado (opción 3).

La store ya es un bus de eventos: toda action pasa por todos los slices. No hace falta otro.

### 5. El host pasa un callback por props

```tsx
<HomeApp onLogout={() => store.dispatch(logout())} /> // ❌
```

**Por qué parece correcto:** el host conoce a todos, así que hace de puente.

**Por qué no:** solo empuja el problema. Ahora quien necesita importar el `logout` de `auth` es el host, y el host tampoco importa de mini apps. Además, la prop pasa a ser parte del tipo en `remotes.d.ts` y hay que pasarla a cada mini app que tenga un botón Salir.

## La pregunta correcta: ¿de quién es la sesión?

El [capítulo 4](04-thunks-api.md#api-del-sdk-y-api-de-la-mini-app) decide dónde vive el estado con la pregunta "¿quién usa este dato?". Para la sesión:

| Quién | Usa la sesión para |
|---|---|
| `home` | Mostrar el nombre y salir |
| `auth` | Entrar |
| `cards`, `investments`, ... | Limpiar los datos del usuario al salir |
| host | Decidir si muestra el login o las pestañas |

Todos la usan. Entonces la sesión es **global**, y su duck vive en el **SDK**, en el `session` que el capítulo 4 ya creó para el perfil.

`auth` no pierde nada: sigue siendo dueña de las **pantallas** de login y de su estado (formulario, error, paso del código por SMS). Lo que sale de ella es el **dato** de la sesión. El dueño de la pantalla y el dueño del dato pueden ser paquetes distintos.

**Por qué sí:** el logout pasa a ser API del SDK, con tipos y con versión. Cualquier mini app lo importa de `@my-org/sdk`, que es el único import permitido.

**Por qué no dejarlo en `auth` y solo exponerlo:** es la opción 2 de arriba. El dato es de todos, así que lo guarda lo que todos ya cargan.

## La solución

### 1. El SDK define el contrato

`sdk/src/ducks/session/session.actions.ts`:

```ts
import { createAction } from '@reduxjs/toolkit'

import type { Profile } from './session.types'

// El hecho: "el usuario entró" y "el usuario salió".
export const loggedIn = createAction<Profile>('session/loggedIn')
export const loggedOut = createAction('session/loggedOut')
```

`sdk/src/ducks/session/session.thunks.ts` (el `loadProfile` del capítulo 4, más el `logout`):

```ts
import { createAppThunk } from '../../store/createAppThunk'
import { loggedOut } from './session.actions'
import type { Profile } from './session.types'

export const loadProfile = createAppThunk('session/profile/load', async (_: void, { extra }) => {
  return extra.api.get<Profile>('/me')
})

// El proceso: avisar al servidor y, salga bien o no, salir localmente.
export const logout = createAppThunk('session/logout', async (_: void, { dispatch, extra }) => {
  try {
    await extra.api.post('/logout')
  } finally {
    dispatch(loggedOut())
  }
})
```

Los ejemplos de este capítulo usan un `post` en el `createApi`, además del `get` del [capítulo 4](04-thunks-api.md#cliente-http-vía-extraargument). El `createApi` completo, con el `post` y la renovación de token, está en el [capítulo 10](10-renovacion-de-token.md#1-el-cliente-del-sdk-recibe-las-funciones-de-token).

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

Tres decisiones aquí:

**¿Por qué separar el hecho (`loggedOut`) del proceso (`logout`)?**

- El thunk `logout` es el **pedido**: llamar al servidor. Puede fallar (sin internet, token ya vencido).
- La action `loggedOut` es el **hecho**: la sesión terminó. Es a ella que reaccionan los slices.
- El `finally` garantiza el hecho aunque el pedido falle. El usuario tocó Salir; tiene que salir, con o sin servidor.
- Otros caminos también terminan la sesión: el servidor responde 401, el token vence. Despachan el mismo `loggedOut`, y todo slice que ya maneja el logout maneja esos casos gratis.

**¿Por qué `createAction` en un archivo aparte, y no un reducer del slice?** El slice importa el `loadProfile` del archivo de thunks (para el `extraReducers`). Si el thunk importara la action del slice, los dos archivos se importarían entre sí. Con las actions en un archivo propio, el slice y los thunks importan de `session.actions.ts`, y no hay ciclo.

**¿Por qué también `loggedIn`?** El login lo hace `auth` (siguiente sección), pero el resultado va a la sesión global. `auth` necesita una action del SDK para escribir ahí, y es esta.

### 2. `home` solo despacha

`mini-app-home/src/screens/HomeScreen.tsx`:

```tsx
import { Button, Text, View } from 'react-native'

import { logout, selectProfile, useAppDispatch, useAppSelector } from '@my-org/sdk'

export const HomeScreen = () => {
  const dispatch = useAppDispatch()
  const profile = useAppSelector(selectProfile)

  return (
    <View>
      <Text>¡Hola, {profile?.name}!</Text>
      <Button onPress={() => dispatch(logout())} title="Salir" />
    </View>
  )
}
```

**Por qué sí:** `home` importa solo del SDK. No sabe quién reacciona al logout, y no necesita saberlo. Si mañana una mini app nueva también limpia datos en el logout, `home` no cambia.

### 3. `auth` escribe en la sesión global

`mini-app-auth/src/ducks/login/login.thunks.ts`:

```ts
import { createAppThunk, loggedIn, type Profile } from '@my-org/sdk'

import type { Credentials } from './login.types'

export const submitLogin = createAppThunk('auth/login/submit', async (credentials: Credentials, { dispatch, extra }) => {
  const profile = await extra.api.post<Profile>('/login', credentials)

  dispatch(loggedIn(profile))
})
```

El thunk `submitLogin` vive en `auth`, porque solo ella llama al endpoint de login (la regla del [capítulo 4](04-thunks-api.md#api-de-la-mini-app)). El slice `auth/login` guarda el estado de la pantalla: `pending`, error, intentos. El resultado, el perfil, va a la sesión del SDK por `loggedIn`.

**Por qué sí:** cada uno guarda lo suyo. `auth` es dueña del formulario; el SDK es dueño de la sesión.

**Por qué no mover también `submitLogin` al SDK:** nadie más que `auth` hace login. Un endpoint que usa una sola mini app se queda en ella, y cambiar ese endpoint no exige subir el `runtimeVersion`.

### 4. Cada mini app limpia su propio estado

`mini-app-cards/src/ducks/cards/cards.slice.ts` (el slice del [capítulo 3](03-store-rtk-duck.md#la-mini-app-inyecta-su-propio-slice), con una línea más):

```ts
import { loggedOut, rootReducer } from '@my-org/sdk'

const slice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadCards.pending, state => { state.status = 'loading' })
      // ... fulfilled y rejected como antes
      .addCase(loggedOut, () => initialState)
  },
  // ...
})
```

Lo mismo vale para el slice `auth/login` y para cualquier slice con datos del usuario.

**Por qué sí:**

- Toda action pasa por todos los slices inyectados. El `loggedOut` llega a `cards` sin que nadie tenga que llamar a `cards`.
- Quien sabe qué limpiar es el dueño del slice. Solo `cards` sabe que la lista de tarjetas es del usuario y que un caché de marcas de tarjeta no lo es.
- Sin esto, el usuario B entra en el mismo teléfono y ve las tarjetas del usuario A hasta que la lista se recarga.

**¿Y si `cards` todavía no cargó?** Entonces su slice no está en la store, y no hay nada que limpiar. El reducer solo necesita existir cuando el estado existe, y los dos llegan juntos, en el `injectInto`.

#### Por qué no resetear la store entera

Se puede envolver el reducer raíz y devolver `undefined` en el logout, lo que reinicia todos los slices de una vez:

```ts
// ❌ como estándar: en el logout, todo slice vuelve a su initialState
const appReducer = (state: RootState | undefined, action: Action) => {
  if (loggedOut.match(action)) {
    return rootReducer(undefined, action)
  }

  return rootReducer(state, action)
}
```

| | Cada slice maneja `loggedOut` | Reset de la store entera |
|---|---|---|
| Quién decide qué se limpia | El dueño del slice | El SDK, por todos |
| Preferencias, idioma, tema | Se quedan (el slice no maneja `loggedOut`) | Desaparecen |
| Mini app que necesita conservar algo | No lo maneja, o maneja solo una parte | No hay forma |
| Ver en el código qué pasa en el logout | Una línea en cada slice | Escondido en el reducer raíz |

El reset total parece más seguro porque nadie se olvida. Pero borra cosas que deberían quedarse y le quita la decisión a quien conoce el dato. Para no olvidarse, usa el checklist del [capítulo 11](11-reglas-checklist.md).

### 5. El host cambia de pantalla solo

Nadie llama a `navigate('Login')` después del logout. El host mira la sesión y renderiza lo que corresponde.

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

`AuthTab` carga `auth/App` con el mismo molde del `CardsTab` del [capítulo 1](01-arquitectura.md#el-host-la-carga-con-import), con `lazy`, `Suspense` y `ErrorBoundary`. `MainTabs` es el navigator de pestañas del capítulo 1.

**Por qué sí:**

- `home` no necesita conocer la pantalla de login, que es de `auth`.
- Cambiar el árbol desmonta las pestañas. Cuando entra el siguiente usuario, cada pantalla se monta de nuevo y carga sus propios datos.
- Es el patrón de flujo de autenticación que recomienda la documentación de React Navigation: pantallas distintas según el estado, y no un `navigate` después del logout.

### 6. Efectos secundarios: listener middleware

Un reducer solo cambia estado. Algunas cosas del logout no son estado: borrar el token del Keychain/Keystore, limpiar un caché en disco, enviar un evento de analytics. Para eso, Redux Toolkit tiene el **listener middleware**: ejecuta una función cuando pasa una action.

`sdk/src/store/listenerMiddleware.ts`:

```ts
import { createListenerMiddleware } from '@reduxjs/toolkit'

// Una sola instancia, en el módulo: en ella se suscriben el host y las mini apps.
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

**¿Por qué una instancia en el módulo, y no dentro de la fábrica?** Para que cualquier paquete se suscriba con `listenerMiddleware.startListening` al inicio de un archivo, sin componente y sin `dispatch`. Como el SDK es singleton, el host y las mini apps hablan con la misma instancia, la que está instalada en la store.

**¿Y la regla "el SDK exporta fábricas, no instancias"?** Sigue valiendo para la store y para el cliente HTTP, que guardan datos. El `listenerMiddleware` es la excepción: solo guarda la lista de quién quiere oír qué. El costo aparece en las pruebas: los listeners registrados en el import valen para todas las stores creadas en el mismo archivo de prueba. Si una prueba necesita empezar de cero, usa `jest.isolateModules`.

#### El efecto obligatorio va en el host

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

`clearCredentials` es la función del host que borra el token del Keychain/Keystore. El módulo completo está en el [capítulo 10](10-renovacion-de-token.md#3-el-host-conecta-el-cliente-al-keychain-y-al-loggedout).

**Por qué en el host:** el Keychain es nativo, y lo nativo es del host (regla 1 del [capítulo 11](11-reglas-checklist.md)). Y el host siempre está cargado. Un efecto que **tiene** que pasar en todo logout no puede depender de que una mini app esté en memoria.

#### El efecto opcional puede ir en la mini app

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
import './cards.listeners' // se suscribe cuando el duck carga

export { loadCards } from './cards.thunks'
export { reset, selectCards, selectError, selectStatus } from './cards.slice'
export type { Card } from './cards.types'
```

**Por qué al inicio del archivo, y no en un componente:** la suscripción pasa una sola vez, cuando el duck de la mini app se carga, junto con el `injectInto` del slice. No depende de que una pantalla esté montada y no se repite cuando la pestaña se monta de nuevo.

**El límite:** el listener solo existe después de que la mini app se descargó. Si el usuario nunca abrió `cards`, el caché tampoco se creó, y no hay nada que limpiar. Si el efecto tiene que correr igual, no es opcional: va al host.

## Del toque en Salir a la pantalla de login

Juntando las piezas, esto es lo que pasa cuando el usuario toca Salir:

1. `home` despacha `logout()`.
2. El thunk llama a `/logout` y, en el `finally`, despacha `loggedOut`.
3. El slice `session` vuelve a `profile: null`. Cada mini app que maneja el `loggedOut` reinicia su propio slice.
4. El listener del host borra el token del Keychain.
5. En el `RootNavigator`, el `useAppSelector(selectIsLoggedIn)` cambia de `true` a `false`, y el componente se renderiza de nuevo.
6. Ahora el `isLoggedIn ? <MainTabs /> : <AuthTab />` elige el `AuthTab`. Las pestañas se desmontan, y `auth` carga.

Nadie llamó a `navigate('Login')`. Es la misma mecánica de un `useAppSelector` que cambia un texto en pantalla, aplicada a todo el árbol de navegación.

El login es el mismo camino, al revés: `auth` despacha `loggedIn(profile)`, el `selectIsLoggedIn` pasa a `true`, y el host cambia el `AuthTab` por las `MainTabs`. `auth` no sabe que existen pestañas, y `home` no sabe que existe una pantalla de login.

Dos cosas que confunden:

- **La sesión reiniciada no causa el logout. Es el logout.** Solo el slice `session` decide si el usuario está logueado. El resto (Keychain, slices, pantalla) reacciona a él.
- **Reiniciar el slice de `auth` no desloguea a nadie.** El slice `auth/login` guarda solo el estado de la pantalla de login. La sesión no es suya; escribe en ella por la action `loggedIn` del SDK.

## ¿Qué cambió? ¿Hay que subir el `runtimeVersion`?

| Cambio | ¿Sube? | Por qué |
|---|---|---|
| Crear `loggedIn`, `loggedOut`, `logout`, `selectIsLoggedIn` y `listenerMiddleware` en el SDK | **Sí** | Export nuevo en el SDK ([capítulo 5](05-versiones.md#cuándo-subirlo)) |
| Agregar el listener middleware en `createAppStore` | **Sí** | Cambia la store que crea el APK |
| Mover la sesión del slice `auth/session` al `session` del SDK | **Sí** | Cambia la forma de la store raíz |
| Una mini app empieza a manejar `loggedOut` en su propio slice | No | El SDK ya exporta la action |
| `home` empieza a despachar `logout` | No | El SDK ya exporta el thunk |
| Cambiar el endpoint de login en `submitLogin` | No | Es un endpoint de `auth` |

Si la sesión ya vivía en `auth`, el cambio sale junto con un `runtimeVersion` nuevo: el SDK gana la sesión, el `auth` de la carpeta nueva deja de tener el slice `auth/session`, y el `home` de la carpeta nueva pasa a importar el `logout` del SDK. El APK viejo sigue leyendo la carpeta vieja, con el arreglo viejo, hasta salir de circulación.

## Prueba

Como en el [capítulo 4](04-thunks-api.md#prueba-del-thunk), una store nueva por prueba:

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

La prueba no llama a `home` ni a `auth`. Revisa el contrato: después del `loggedOut`, ningún dato del usuario queda en la store.

## La regla práctica para otros casos

El logout es un ejemplo. Los mismos caminos sirven para otras conversaciones entre mini apps:

| Una mini app quiere... | Camino | Ejemplo |
|---|---|---|
| Avisar que algo pasó | Action en el SDK; a quien le importe la maneja en su propio slice | Logout, cambio de cuenta, cambio de idioma |
| Leer un dato de otra | El dato es global: duck y selector en el SDK | `home` muestra el total de la factura de `cards` |
| Disparar un efecto que no es estado | Listener registrado por quien hace el efecto | Borrar caché, analytics |
| Avisar de algo que es solo suyo, para quien quiera oírlo | Contrato directo: el evento documentado por la propia mini app ([capítulo 9](09-contratos-directos.md)) | A avisa que cambió un precio |
| Abrir la pantalla de otra | Navegación del host, con los nombres de ruta exportados por el SDK | `home` abre la pestaña de tarjetas |

En la última fila, la mini app llama a `navigation.navigate(routes.cards)`, con `routes` viniendo del SDK. React Navigation sube la acción hasta el navigator del host, que es quien tiene la ruta.

Y lo que nunca cambia: **la mini app importa solo del SDK.** Si la comunicación parece exigir importar otra mini app, la pregunta es "¿qué de esto es global?". Si la respuesta es "nada", es un contrato directo ([capítulo 9](09-contratos-directos.md)). Si es "esto", va al SDK.

## Resumen

| Opción | ¿Funciona hoy? | Por qué no / por qué sí |
|---|---|---|
| Importar el duck de `auth` | En el monorepo, sí | Dos copias del slice, se rompe en el próximo deploy de `auth` |
| Exponer el duck por Module Federation | Con internet, sí | El logout depende del CDN; contrato sin versión |
| Despachar por el string del `type` | Si `auth` cargó | Contrato invisible, sin tipos |
| Event emitter | Si `auth` cargó | Segundo canal fuera de la store y de las pruebas |
| Callback del host | Sí | El host pasa a importar de una mini app |
| **Sesión en el SDK + `loggedOut` + cada slice limpia lo suyo** | **Sí** | **Contrato tipado y versionado; nadie conoce a nadie** |
