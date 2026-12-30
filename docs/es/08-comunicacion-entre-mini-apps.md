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

Los ejemplos de este capítulo usan un `post` en el `createApi`, además del `get` del [capítulo 4](04-thunks-api.md#cliente-http-vía-extraargument). El `createApi` completo, con el `post` y la renovación de token, está en el [capítulo 9](09-renovacion-de-token.md#1-el-cliente-del-sdk-recibe-las-funciones-de-token).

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

El reset total parece más seguro porque nadie se olvida. Pero borra cosas que deberían quedarse y le quita la decisión a quien conoce el dato. Para no olvidarse, usa el checklist del [capítulo 10](10-reglas-checklist.md).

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

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore, createListenerMiddleware } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { rootReducer } from './rootReducer'

export const createAppStore = ({ api }: { api: Api }) => {
  // Creado dentro de la fábrica: una instancia por store, como la propia store.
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

**¿Por qué el middleware se crea dentro de la fábrica?** Por la misma razón que la store ([capítulo 3](03-store-rtk-duck.md#la-store-vive-en-el-sdk-y-acepta-slices-inyectados)): una instancia en el módulo se compartiría entre stores de prueba, y se duplicaría si el SDK se evaluara dos veces.

**¿Por qué `addListener` en vez de `listener.startListening`?** `startListening` necesita la instancia del middleware, que queda encerrada en la fábrica. `addListener` es una action: quien tiene el `dispatch` registra un listener. El host y las mini apps tienen el `dispatch`, y solo eso.

#### El efecto obligatorio va en el host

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

`clearCredentials` es la función del host que borra el token del Keychain/Keystore. El módulo completo está en el [capítulo 9](09-renovacion-de-token.md#3-el-host-conecta-el-cliente-al-keychain-y-al-loggedout).

**Por qué en el host:** el Keychain es nativo, y lo nativo es del host (regla 1 del [capítulo 10](10-reglas-checklist.md)). Y el host siempre está cargado. Un efecto que **tiene** que pasar en todo logout no puede depender de que una mini app esté en memoria.

#### El efecto opcional puede ir en la mini app

`mini-app-cards/src/App.tsx`:

```tsx
import { useEffect } from 'react'

import { addAppListener, loggedOut, useAppDispatch } from '@my-org/sdk'

import { clearCardImagesCache } from './cache/cardImages'
import { CardsScreen } from './screens/CardsScreen'

const App = () => {
  const dispatch = useAppDispatch()

  useEffect(() => {
    // El dispatch devuelve la función que quita el listener.
    return dispatch(addAppListener({ actionCreator: loggedOut, effect: clearCardImagesCache }))
  }, [dispatch])

  return <CardsScreen />
}

export default App
```

**Por qué en el `useEffect`:** la mini app no tiene la instancia de la store, solo el `dispatch` del contexto. Y el `useEffect` quita el listener cuando la mini app se desmonta, así no se duplica cada vez que la pestaña se monta.

**El límite:** el listener solo existe después de que el usuario abrió la pestaña. Si nunca abrió `cards`, el caché tampoco se creó, y no hay nada que limpiar. Si el efecto tiene que ejecutarse igual, no es opcional: va al host.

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

## Quién oye qué: evento, estado y las herramientas de Redux

Hasta aquí aparecieron varias piezas: action, `addCase`, thunk, listener, selector. Esta sección junta todo y responde dos preguntas: **para qué sirve cada una** y **por qué una mini app no puede oír a otra**.

### Una comparación: el edificio

Piensa en la app como un edificio de departamentos:

| En el edificio | En la app | En el logout |
|---|---|---|
| El edificio: portería, ascensor, luz | El **host** | Crea la store, tiene el Keychain |
| El reglamento, con la lista de avisos que existen | El **SDK** | Define el aviso `loggedOut` |
| Los departamentos | Las **mini apps** | `home`, `auth`, `cards` |
| Un aviso por el altavoz: suena una vez, lo oye quien está en casa | Una **action** | "El vecino salió" (`loggedOut`) |
| El cartel de la portería: muestra cómo están las cosas ahora | El **estado** | `profile: null` |
| Cada departamento ordena su propia casa cuando oye el aviso | Un **reducer** (`addCase`) | `cards` vacía la lista |
| El conserje hace una tarea cuando oye un aviso | Un **listener** | Borrar el token del Keychain |
| El administrador con una lista de tareas: llama a empresas, mira el cartel y al final da el aviso | Un **thunk** | El `logout` llama al servidor y despacha `loggedOut` |
| Mirar el cartel | Un **selector** (`useAppSelector`) | El host ve que nadie está logueado y muestra el login |

Dos detalles de la comparación valen para el resto de la sección:

- **Un departamento no golpea la puerta de otro.** Usa el altavoz, y solo con los avisos del reglamento.
- **Quien llega después no oyó el aviso, pero puede leer el cartel.**

### Para qué sirve cada cosa

| Pieza | Responde a | Puede | No puede | En el logout |
|---|---|---|---|---|
| **Action** | "¿Qué pasó?" | Ser despachada por cualquier paquete que importe del SDK | Tener lógica: es solo `{ type, payload }` | `loggedOut` |
| **Reducer** (`addCase`) | "¿Cómo queda **mi** estado después de esto?" | Calcular el estado nuevo, usando funciones puras del duck | Despachar, llamar a la API, correr efectos, ser `async` | `cards` vuelve al `initialState` |
| **Thunk** | "¿Qué hacer, en qué orden y con qué condición?" | Leer el estado, llamar a la API, decidir, despachar actions | Ser oído por un reducer: es una función, no un evento | El `logout` |
| **Listener** | "Pasó X. ¿Qué efecto corro?" | Correr efectos `async` y despachar actions | Oír lo que pasó antes de registrarse | Borrar el Keychain |
| **Selector** + `useAppSelector` | "¿Cómo está ahora?" | Leer el estado y renderizar de nuevo cuando cambia | Saber que pasó un evento | El `RootNavigator` muestra el login |

### Por qué una mini app no puede oír a otra

Tres motivos, del más práctico al más importante:

1. **Para oír una action hay que importarla, y una mini app no importa de otra mini app** ([capítulo 1](01-arquitectura.md#la-regla-de-importación)). El `addCase(logout, ...)` de `cards` necesitaría un `import` de `auth`. La salida de escribir el `type` a mano es el contrato invisible de la [opción 3](#3-despachar-la-action-por-el-nombre).
2. **La otra puede ni estar cargada.** Las mini apps se descargan cuando el usuario abre la pestaña. Una action definida dentro de `auth` solo existe después de que `auth` se descarga.
3. **Nadie necesita oír a nadie.** Todos hablan con la misma store. Quien avisa despacha una action del SDK, y quien quiere enterarse oye esa action. Ninguno sabe que el otro existe.

```
mini app home ── dispatch(logout()) ──► store ──► reducer de session   (borra el perfil)
                                          ├────► reducer de cards     (borra las tarjetas)
                                          ├────► listener del host    (borra el Keychain)
                                          └────► useAppSelector       (el host muestra el login)
```

`home` no sabe quién oye. `cards` no sabe quién avisó. Las dos solo conocen el SDK. Por eso, cuando una mini app necesita avisar a las otras de algo nuevo, el primer paso es **crear la action en el SDK**. Es un export nuevo, así que pide un `runtimeVersion` nuevo ([capítulo 5](05-versiones.md#cuándo-subirlo)).

### El thunk organiza, el reducer solo ordena

El reducer no puede despachar ni llamar a la API, pero el thunk sí. En el thunk viven las reglas de "cuándo" y "si":

```ts
// mini-app-cards/src/ducks/cards/cards.thunks.ts
export const blockCard = createAppThunk('cards/block', async (cardId: string, { dispatch, getState, extra }) => {
  const card = selectCardById(getState(), cardId)

  // Regla: no bloquea una tarjeta que ya está bloqueada.
  if (card?.status === 'blocked') {
    return
  }

  await extra.api.post(`/cards/${cardId}/block`)

  // Después de bloquear, recarga la lista.
  dispatch(loadCards())
})
```

No toda regla de negocio va en el thunk. Depende del tipo:

| Tipo de regla | Ejemplo | Dónde vive |
|---|---|---|
| Cálculo sobre los datos | Ordenar, agrupar, elegir el destacado | Función pura en el duck, usada en el reducer o en un `createSelector` ([capítulo 4](04-thunks-api.md#la-regla-de-negocio-vive-en-el-duck)) |
| Cuándo llamar, en qué orden, con qué condición | "No bloquea dos veces", "después de bloquear, recarga" | Thunk |
| Efecto cuando algo pasa | "Al salir, borra el caché" | Listener |

#### La action es un aviso, no una orden

Un error común es que el thunk salga mandando a cada paquete a hacer su parte:

```ts
// ❌ el thunk le da una orden a cada uno
export const logout = createAppThunk('session/logout', async (_: void, { dispatch }) => {
  dispatch(resetSession())
  dispatch(resetCards()) // ¿importado de la mini app cards?
  dispatch(resetInvestments()) // ¿y cuando nazca una mini app nueva?
})
```

```ts
// ✅ el thunk da un aviso, y cada uno decide qué hacer
export const logout = createAppThunk('session/logout', async (_: void, { dispatch, extra }) => {
  try {
    await extra.api.post('/logout')
  } finally {
    dispatch(loggedOut())
  }
})
```

**Por qué no la versión ❌:** el SDK tendría que conocer todas las mini apps, y no puede importar de ellas. Y cada mini app nueva obligaría a cambiar el thunk.

**Por qué sí la versión ✅:** la guía de estilo de Redux recomienda modelar las actions como **eventos** ("el usuario salió"), y no como **comandos** ("borra las tarjetas"). Un evento puede ser oído por todos los reducers que haga falta. Una mini app nueva reacciona al logout con un `addCase`, sin que nadie toque el `logout`.

### La trampa: quien llega después pierde el aviso

Imagina un duck `featureFlags` en el SDK, que el host carga al abrir la app con el thunk `fetchFeatureFlags`. Parece natural que `cards` oiga ese thunk para mostrar un "cargando":

```ts
// ❌ mini-app-cards: copia el "cargando" de otro duck
builder
  .addCase(fetchFeatureFlags.pending, state => {
    state.status = 'loading'
  })
  .addCase(fetchFeatureFlags.fulfilled, state => {
    state.status = 'idle'
  })
```

El problema aparece en el orden real de las cosas:

```
1. la app abre, y el host despacha fetchFeatureFlags
2. pending   → el slice de cards todavía no existe (nadie abrió la pestaña)
3. el usuario abre la pestaña Tarjetas, y el slice de cards se inyecta
4. fulfilled → cards ve solo este, sin haber visto el pending
```

En la comparación del edificio: el aviso sonó antes de que el vecino llegara. Según cuándo se abra la pestaña, `cards` muestra la pantalla antes de tiempo o se queda "cargando" para siempre. Y ahora hay **dos** "cargando" para lo mismo, que terminarán no coincidiendo.

**Lo correcto es leer el cartel.** "¿Las flags están cargando?" es una pregunta sobre **ahora**, así que la respuesta viene del estado:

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

Funciona en cualquier orden: si la pestaña se abrió antes, durante o después de la carga, el selector devuelve la situación real.

¿Y si `cards` necesita **hacer** algo cuando llegan las flags, como cargar las tarjetas de un endpoint que depende de una flag? El disparador sigue siendo el estado, en un `useEffect`:

```tsx
const flagsStatus = useAppSelector(selectFeatureFlagsStatus)
const useNewApi = useAppSelector(selectUseNewCardsApi)

useEffect(() => {
  if (flagsStatus === 'success') {
    dispatch(loadCards({ useNewApi }))
  }
}, [dispatch, flagsStatus, useNewApi])
```

**¿Y por qué el `loggedOut` no cae en esta trampa?** Porque su `addCase` solo **borra su propio dato**. Si `cards` no existía cuando pasó el logout, tampoco tenía datos que borrar. Cuando se inyecte, empieza en el `initialState`, que es el estado correcto después de un logout. Perder este aviso no deja a nadie con información equivocada.

### La regla práctica

| Quiero... | Herramienta | Ejemplo |
|---|---|---|
| Cambiar **mi** estado porque algo pasó | `addCase` de una action del SDK | `loggedOut` → borra las tarjetas |
| Saber cómo **está** algo que no es mío | Selector del SDK | ¿Las flags están cargando? ¿El usuario está logueado? |
| Hacer algo porque el estado **está** de cierta forma | `useEffect` leyendo el selector | Flags listas → carga las tarjetas |
| Hacer algo porque un evento **pasó** | `addAppListener` | Salió → borra el caché de imágenes |
| Organizar llamadas y reglas de "cuándo" y "si" | Thunk | Bloquear la tarjeta solo si no está bloqueada |

Para elegir entre `useEffect` y listener: si la condición se escribe mirando **solo el estado** ("las flags están listas"), usa `useEffect`. Si es "**cuando** pase X" ("el usuario acaba de salir"), usa listener. Mirando solo el estado, `profile: null` puede ser "salió ahora" o "nunca entró". Solo el evento dice cuál de los dos.

Y la regla que vale para todo: **un reducer nunca despacha, nunca llama a la API y nunca corre un efecto.** DevTools vuelve a ejecutar las actions cuando viajas en el tiempo, y cada prueba crea una store nueva. Un efecto dentro del reducer volvería a correr en esos casos.

## ¿Qué cambió? ¿Hay que subir el `runtimeVersion`?

| Cambio | ¿Sube? | Por qué |
|---|---|---|
| Crear `loggedIn`, `loggedOut`, `logout`, `selectIsLoggedIn` y `addAppListener` en el SDK | **Sí** | Export nuevo en el SDK ([capítulo 5](05-versiones.md#cuándo-subirlo)) |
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
| Abrir la pantalla de otra | Navegación del host, con los nombres de ruta exportados por el SDK | `home` abre la pestaña de tarjetas |

En la última fila, la mini app llama a `navigation.navigate(routes.cards)`, con `routes` viniendo del SDK. React Navigation sube la acción hasta el navigator del host, que es quien tiene la ruta.

Para elegir entre `addCase`, listener, `useEffect` y selector, mira [Quién oye qué](#quién-oye-qué-evento-estado-y-las-herramientas-de-redux).

Y lo que nunca cambia: **la mini app importa solo del SDK.** Si la comunicación parece exigir importar otra mini app, la pregunta es "¿qué de esto es global?". La respuesta va al SDK.

## Resumen

| Opción | ¿Funciona hoy? | Por qué no / por qué sí |
|---|---|---|
| Importar el duck de `auth` | En el monorepo, sí | Dos copias del slice, se rompe en el próximo deploy de `auth` |
| Exponer el duck por Module Federation | Con internet, sí | El logout depende del CDN; contrato sin versión |
| Despachar por el string del `type` | Si `auth` cargó | Contrato invisible, sin tipos |
| Event emitter | Si `auth` cargó | Segundo canal fuera de la store y de las pruebas |
| Callback del host | Sí | El host pasa a importar de una mini app |
| **Sesión en el SDK + `loggedOut` + cada slice limpia lo suyo** | **Sí** | **Contrato tipado y versionado; nadie conoce a nadie** |
