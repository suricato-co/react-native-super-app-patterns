# 10. Token: quién lo guarda y quién lo renueva

El [capítulo 8](08-comunicacion-entre-mini-apps.md) puso la sesión en el SDK y terminó el logout con el `loggedOut`. Falta la pregunta que viene justo después: **el access token vence. ¿Quién lo renueva, y dónde se guarda?**

Respuesta corta: lo renueva el **cliente HTTP del SDK** (`createApi`). Los tokens viven en el **Keychain/Keystore**, a través del host. Ninguno de los dos pasa por la store.

## Dónde vive cada pieza

| Pieza | Dónde vive | Por qué |
|---|---|---|
| Access token y refresh token | Keychain/Keystore, por el módulo `credentials` del host | Es nativo, y lo nativo es del host |
| La renovación | En el `createApi`, en el SDK | Toda llamada a la API pasa por él |
| El perfil y el "está logueado" | En el slice `session`, en el SDK ([capítulo 8](08-comunicacion-entre-mini-apps.md#1-el-sdk-define-el-contrato)) | Las pantallas necesitan leerlos |
| El fin de la sesión | La action `loggedOut` | Todo slice ya reacciona a ella |

## Qué no hacer

### 1. Manejar el 401 en cada thunk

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

**Por qué parece correcto:** cada thunk es dueño de su propia llamada ([capítulo 4](04-thunks-api.md#regla)), así que parece natural que también maneje el error.

**Por qué no:**

- Cada thunk de cada mini app tiene que acordarse de hacerlo. Basta que uno se olvide, y esa pantalla saca al usuario cuando vence el token.
- El código de la renovación se repite en decenas de lugares, en paquetes de equipos distintos.
- Dos pantallas abiertas a la vez renuevan a la vez. Con refresh token rotativo, la segunda renovación usa un refresh token que la primera ya invalidó, y el usuario cae en el login sin motivo.

### 2. Guardar el token en la store

```ts
const initialState: SessionState = { accessToken: null, profile: null, status: 'idle' } // ❌
```

**Por qué parece correcto:** la sesión ya está en el slice `session`, y el token parece parte de ella.

**Por qué no:**

- Todo lo que está en la store aparece en Redux DevTools y cualquier mini app puede leerlo con un selector. Una mini app de un socio pasa a tener el token del usuario.
- Si algún día la store se persiste (para abrir la app más rápido, por ejemplo), el token va con ella, fuera del Keychain.
- Ninguna pantalla necesita el token. Solo lo necesita el cliente HTTP.

En la store quedan el perfil y el "está logueado", que usan las pantallas. El token queda afuera.

### 3. Renovar en la mini app `auth`

**Por qué parece correcto:** `auth` hace el login, así que parece la dueña natural del token.

**Por qué no:** la renovación tiene que funcionar en toda llamada, incluso cuando `auth` ni se descargó. Con la sesión guardada, la app se abre directo en las pestañas, y `auth` solo se carga cuando alguien necesita hacer login ([capítulo 8](08-comunicacion-entre-mini-apps.md#3-despachar-la-action-por-el-nombre)). Si la renovación viviera en ella, el primer token vencido sacaría al usuario.

`auth` sigue haciendo el login. Solo no guarda ni renueva el token.

### 4. Que el SDK hable directo con el Keychain

```ts
// sdk/src/api/createApi.ts
import * as Keychain from 'react-native-keychain' // ❌
```

**Por qué parece correcto:** el cliente HTTP necesita el token, y el token está en el Keychain. Leerlo directo parece el camino más corto.

**Por qué no:**

- El Keychain es nativo, y lo nativo es del host (regla 1 del [capítulo 11](11-reglas-checklist.md)). El SDK deja de ser JS puro.
- La prueba del cliente pasa a necesitar un mock nativo, en vez de funciones falsas.
- El host pierde la elección de dónde y cómo guardar (Keychain con biometría, otra lib, otra política).

## La solución

### 1. El cliente del SDK recibe las funciones de token

El `createApi` del [capítulo 4](04-thunks-api.md#cliente-http-vía-extraargument) recibía solo la URL. Ahora acepta un segundo argumento, opcional: el `storage`, con tres funciones que entrega el host. El código queda en cuatro partes pequeñas: `send` hace la llamada, `callRefresh` cambia los tokens, `refresh` garantiza un cambio a la vez y `request` junta todo.

`sdk/src/api/createApi.ts`:

```ts
export type Tokens = { accessToken: string; refreshToken: string }

// Lo que el host le entrega al cliente.
export type TokenStorage = {
  getTokens: () => Promise<Tokens | null>
  saveTokens: (tokens: Tokens) => Promise<void>
  onSessionExpired: () => void
}

export const createApi = (baseUrl: string, storage?: TokenStorage) => {
  // Hace la llamada con el access token actual.
  const send = async (path: string, options: RequestInit = {}) => {
    const tokens = await storage?.getTokens()
    const authorization = tokens ? { Authorization: `Bearer ${tokens.accessToken}` } : {}

    return fetch(`${baseUrl}${path}`, {
      ...options,
      headers: { 'Content-Type': 'application/json', ...authorization }
    })
  }

  // Cambia el refresh token por tokens nuevos. Devuelve si salió bien.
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

  // Una renovación a la vez: quien llega después espera la que ya está corriendo.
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

    // Token vencido: renueva y vuelve a intentar, una sola vez.
    if (response.status === 401 && storage) {
      const renewed = await refresh()

      if (!renewed) {
        storage.onSessionExpired()
        throw new Error('Sesión vencida')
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

`sdk/src/index.ts` también exporta los tipos, que usan el host y `auth`:

```ts
export type { Tokens, TokenStorage } from './api/createApi'
```

El flujo, en una llamada cualquiera:

```
thunk → extra.api.get('/cards')
      → 401
      → el cliente llama a /auth/refresh con el refresh token
          → salió bien: guarda los tokens nuevos y repite la llamada una vez
          → salió mal: onSessionExpired() → loggedOut
```

**Por qué en el cliente:** todo thunk, del SDK, del host o de una mini app, ya recibe este cliente como `extra.api` ([capítulo 4](04-thunks-api.md#api-del-sdk-y-api-de-la-mini-app)). La renovación sirve para todos, en un solo lugar, y ningún thunk sabe que existe.

**Por qué el segundo argumento es opcional:** sin él, el cliente no manda token ni renueva. Las llamadas del [capítulo 3](03-store-rtk-duck.md#el-host-crea-la-store-y-el-provider) y el `brokerClient` del [capítulo 4](04-thunks-api.md#mini-app-que-habla-con-otro-backend), que pasan solo la URL, siguen funcionando.

### 2. Los detalles que importan

**Una renovación a la vez.** Si cinco llamadas reciben 401 juntas, solo la primera llama a `/auth/refresh`. Las otras encuentran el `refreshing` ya definido y esperan la misma renovación. Sin esto, con refresh token rotativo (cada renovación devuelve un refresh token nuevo e invalida el anterior), la segunda renovación usaría un refresh token ya invalidado y fallaría.

**Repite una sola vez.** Después de renovar, el `request` llama al `send` de nuevo, pero no revisa el 401 una segunda vez. Si el servidor vuelve a responder 401, se convierte en un error común, en vez de un loop de renovaciones.

**El `callRefresh` usa `fetch` directo.** Si pasara por el `request`, un 401 del propio refresh dispararía otra renovación.

**¿Falló la renovación? Es logout.** El refresh token también venció, o fue revocado. No queda otra que pedir login de nuevo. El cliente llama al `onSessionExpired`, y el host despacha el `loggedOut`.

### 3. El host conecta el cliente al Keychain y al `loggedOut`

`host/src/auth/credentials.ts`:

```ts
import * as Keychain from 'react-native-keychain'

import type { Tokens } from '@my-org/sdk'

// El cliente pide los tokens en cada llamada: guárdalos en memoria para no ir al Keychain cada vez.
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
  // La store se declara justo abajo. No hay problema: esto solo corre cuando una llamada falla.
  onSessionExpired: () => store.dispatch(loggedOut()),
  saveTokens
})

const store = createAppStore({ api })

listenerMiddleware.startListening({ actionCreator: loggedOut, effect: clearCredentials })
```

El listener es el mismo del [capítulo 8](08-comunicacion-entre-mini-apps.md#el-efecto-obligatorio-va-en-el-host). Cuando la renovación falla, toda la cadena ya está lista:

1. El cliente llama al `onSessionExpired`, y el host despacha `loggedOut`.
2. Cada slice vuelve a su `initialState` ([capítulo 8](08-comunicacion-entre-mini-apps.md#4-cada-mini-app-limpia-su-propio-estado)).
3. El listener del host borra el Keychain.
4. El `RootNavigator` ve `selectIsLoggedIn` en falso y muestra el login ([capítulo 8](08-comunicacion-entre-mini-apps.md#5-el-host-cambia-de-pantalla-solo)).

Nadie escribió código nuevo para "el token venció y no se pudo renovar". Es el mismo camino del botón Salir.

**Por qué el host entrega funciones, y no el token:** el token cambia en cada renovación. Con funciones, el cliente siempre pide el actual, y quien decide dónde vive sigue siendo el host.

### 4. `auth` guarda los tokens en el login

`auth` no habla con el Keychain. Le entrega los tokens al cliente, que se los pasa al host.

`mini-app-auth/src/ducks/login/login.thunks.ts` (el `submitLogin` del [capítulo 8](08-comunicacion-entre-mini-apps.md#3-auth-escribe-en-la-sesión-global), ahora con los tokens):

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

**Por qué sí:** los tokens van de la respuesta del login directo al Keychain, sin pasar por la store. El `loggedIn` lleva solo el perfil.

**Por qué importa el orden:** el `loggedIn` hace que el host cambie el login por las pestañas, y las pestañas empiezan a llamar a la API enseguida. Los tokens tienen que estar guardados antes.

## Al abrir la app

No cambia nada. El `loadProfile` que el host despacha al abrir ([capítulo 4](04-thunks-api.md#en-el-host-saludo-con-el-perfil-del-usuario)) pasa por el mismo cliente. Si el access token guardado venció mientras la app estaba cerrada, la primera llamada recibe 401, el cliente renueva y repite. Si el refresh token también venció, el usuario va al login.

## ¿Qué cambió? ¿Hay que subir el `runtimeVersion`?

| Cambio | ¿Sube? | Por qué |
|---|---|---|
| La lógica de renovación o el header en el `createApi` | **Sí**, y APK nuevo | El SDK que corre es el del APK ([capítulo 5](05-versiones.md#algo-que-confunde-el-sdk-que-corre-es-el-del-apk)) |
| La ruta `/auth/refresh` o el formato de la respuesta | **Sí**, y APK nuevo | Vive dentro del `createApi` |
| El módulo `credentials` del host | APK nuevo | Es código del host |
| El `submitLogin` o las pantallas de login | No | Es código de `auth`, publicado en el CDN |

Por eso conviene dejar el cliente **pequeño y estable**: renovar en el 401, una renovación a la vez, repetir una sola vez y, si falla, hacer logout. El contrato con el backend (`/auth/refresh`, `{ accessToken, refreshToken }`) también casi nunca cambia. Lo que cambia seguido, el flujo de login, queda en `auth` y sale por el CDN.

## Prueba

El cliente es una función simple sobre `fetch`. La prueba cambia el `fetch` y pasa funciones de token en memoria:

```ts
import { createApi, type Tokens } from '@my-org/sdk'

// Los tokens viven en una variable, en lugar del Keychain.
let tokens: Tokens = { accessToken: 'old', refreshToken: 'r1' }

const storage = {
  getTokens: async () => tokens,
  onSessionExpired: jest.fn(),
  saveTokens: async (next: Tokens) => {
    tokens = next
  }
}

const reply = (status: number, body: unknown = {}) => ({ json: async () => body, ok: status < 400, status })

// El servidor de mentira: el refresh devuelve tokens nuevos, y las otras rutas solo aceptan el token nuevo.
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

Dos llamadas reciben 401 al mismo tiempo, y el refresh ocurre una sola vez. Para probar el logout, haz que `/auth/refresh` responda 401 y revisa que se llamó al `onSessionExpired`.

## Resumen

| Opción | Por qué no / por qué sí |
|---|---|
| Manejar el 401 en cada thunk | Repetido en todos lados; uno olvidado saca al usuario; renovaciones en paralelo |
| Token en la store | Visible en DevTools y para cualquier mini app |
| Renovar en `auth` | `auth` puede ni estar cargada |
| SDK leyendo el Keychain | Nativo en el SDK; la prueba necesita un mock nativo |
| **Renovar en el `createApi`, tokens en el Keychain del host, la falla se vuelve `loggedOut`** | **Un solo lugar, para todas las llamadas; el token nunca pasa por la store** |
