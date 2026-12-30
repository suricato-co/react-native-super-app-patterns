# 10. Token: quem guarda e quem renova

O [capítulo 8](08-comunicacao-entre-mini-apps.md) colocou a sessão no SDK e terminou o logout com o `loggedOut`. Falta a pergunta que vem logo depois: **o access token expira. Quem renova, e onde ele fica guardado?**

Resposta curta: quem renova é o **cliente HTTP do SDK** (`createApi`). Os tokens ficam no **Keychain/Keystore**, pelo host. Nenhum dos dois passa pela store.

## Onde cada peça mora

| Peça | Onde mora | Por quê |
|---|---|---|
| Access token e refresh token | Keychain/Keystore, pelo módulo `credentials` do host | É nativo, e nativo é do host |
| A renovação | No `createApi`, no SDK | Toda chamada de API passa por ele |
| O perfil e o "está logado" | No slice `session`, no SDK ([capítulo 8](08-comunicacao-entre-mini-apps.md#1-o-sdk-define-o-contrato)) | As telas precisam ler |
| O fim da sessão | A action `loggedOut` | Todo slice já reage a ela |

## O que não fazer

### 1. Tratar o 401 em cada thunk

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

**Por que parece certo:** cada thunk é dono da própria chamada ([capítulo 4](04-thunks-api.md#regra)), então parece natural ele tratar o erro também.

**Por que não:**

- Cada thunk de cada mini app precisa lembrar de fazer isso. Basta um esquecer, e aquela tela derruba o usuário quando o token vence.
- O código da renovação se repete em dezenas de lugares, em pacotes de times diferentes.
- Duas telas abertas ao mesmo tempo renovam ao mesmo tempo. Com refresh token rotativo, a segunda renovação usa um refresh token que a primeira já invalidou, e o usuário cai no login sem motivo.

### 2. Guardar o token na store

```ts
const initialState: SessionState = { accessToken: null, profile: null, status: 'idle' } // ❌
```

**Por que parece certo:** a sessão já está no slice `session`, e o token parece parte dela.

**Por que não:**

- Tudo o que está na store aparece no Redux DevTools e pode ser lido por qualquer mini app com um seletor. Um mini app de parceiro passa a ter o token do usuário.
- Se um dia a store for persistida (para abrir o app mais rápido, por exemplo), o token vai junto, fora do Keychain.
- Nenhuma tela precisa do token. Quem precisa é só o cliente HTTP.

Na store ficam o perfil e o "está logado", que as telas usam. O token fica fora.

### 3. Renovar no mini app `auth`

**Por que parece certo:** o `auth` faz o login, então ele parece o dono natural do token.

**Por que não:** a renovação precisa funcionar em toda chamada, inclusive quando o `auth` nem foi baixado. Com a sessão salva, o app reabre direto nas abas, e o `auth` só é carregado quando alguém precisa fazer login ([capítulo 8](08-comunicacao-entre-mini-apps.md#3-despachar-a-action-pelo-nome)). Se a renovação morasse nele, o primeiro token vencido derrubaria o usuário.

O `auth` continua fazendo o login. Ele só não guarda nem renova o token.

### 4. O SDK falar direto com o Keychain

```ts
// sdk/src/api/createApi.ts
import * as Keychain from 'react-native-keychain' // ❌
```

**Por que parece certo:** o cliente HTTP precisa do token, e o token está no Keychain. Ler direto parece o caminho mais curto.

**Por que não:**

- O Keychain é nativo, e nativo é do host (regra 1 do [capítulo 11](11-regras-checklist.md)). O SDK deixa de ser JS puro.
- O teste do cliente passa a precisar de um mock nativo, em vez de funções falsas.
- O host perde a escolha de onde e como guardar (Keychain com biometria, outra lib, outra política).

## A solução

### 1. O cliente do SDK recebe as funções de token

O `createApi` do [capítulo 4](04-thunks-api.md#cliente-http-via-extraargument) recebia só a URL. Agora ele aceita um segundo argumento, opcional: o `storage`, com três funções que o host fornece. O código fica em quatro partes pequenas: `send` faz a chamada, `callRefresh` troca os tokens, `refresh` garante uma troca por vez e `request` junta tudo.

`sdk/src/api/createApi.ts`:

```ts
export type Tokens = { accessToken: string; refreshToken: string }

// O que o host entrega ao cliente.
export type TokenStorage = {
  getTokens: () => Promise<Tokens | null>
  saveTokens: (tokens: Tokens) => Promise<void>
  onSessionExpired: () => void
}

export const createApi = (baseUrl: string, storage?: TokenStorage) => {
  // Faz a chamada com o access token atual.
  const send = async (path: string, options: RequestInit = {}) => {
    const tokens = await storage?.getTokens()
    const authorization = tokens ? { Authorization: `Bearer ${tokens.accessToken}` } : {}

    return fetch(`${baseUrl}${path}`, {
      ...options,
      headers: { 'Content-Type': 'application/json', ...authorization }
    })
  }

  // Troca o refresh token por tokens novos. Devolve se deu certo.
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

  // Uma renovação por vez: quem chega depois espera a que já está rodando.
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

    // Token vencido: renova e tenta de novo, uma vez só.
    if (response.status === 401 && storage) {
      const renewed = await refresh()

      if (!renewed) {
        storage.onSessionExpired()
        throw new Error('Sessão expirada')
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

`sdk/src/index.ts` também exporta os tipos, que o host e o `auth` usam:

```ts
export type { Tokens, TokenStorage } from './api/createApi'
```

O fluxo, numa chamada qualquer:

```
thunk → extra.api.get('/cards')
      → 401
      → o cliente chama /auth/refresh com o refresh token
          → deu certo: salva os tokens novos e repete a chamada uma vez
          → deu errado: onSessionExpired() → loggedOut
```

**Por que no cliente:** todo thunk, do SDK, do host ou de um mini app, já recebe esse cliente como `extra.api` ([capítulo 4](04-thunks-api.md#api-do-sdk-e-api-do-mini-app)). A renovação vale para todos, num lugar só, e nenhum thunk sabe que ela existe.

**Por que o segundo argumento é opcional:** sem ele, o cliente não manda token nem renova. As chamadas do [capítulo 3](03-store-rtk-duck.md#o-host-cria-a-store-e-o-provider) e o `brokerClient` do [capítulo 4](04-thunks-api.md#mini-app-que-fala-com-outro-backend), que usam só a URL, continuam funcionando.

### 2. Os detalhes que importam

**Uma renovação por vez.** Se cinco chamadas recebem 401 juntas, só a primeira chama o `/auth/refresh`. As outras encontram o `refreshing` preenchido e esperam a mesma renovação. Sem isso, com refresh token rotativo (cada renovação devolve um refresh token novo e invalida o anterior), a segunda renovação usaria um refresh token já invalidado e falharia.

**Repete uma vez só.** Depois de renovar, o `request` chama o `send` de novo, mas não confere o 401 uma segunda vez. Se o servidor responder 401 de novo, vira um erro comum, em vez de um loop de renovações.

**O `callRefresh` usa `fetch` direto.** Se ele passasse pelo `request`, um 401 do próprio refresh dispararia outra renovação.

**Renovação falhou? É logout.** O refresh token também venceu, ou foi revogado. Não há o que fazer além de pedir login de novo. O cliente chama o `onSessionExpired`, e o host despacha o `loggedOut`.

### 3. O host liga o cliente ao Keychain e ao `loggedOut`

`host/src/auth/credentials.ts`:

```ts
import * as Keychain from 'react-native-keychain'

import type { Tokens } from '@my-org/sdk'

// O cliente pede os tokens a cada chamada: guarde em memória para não ir ao Keychain toda vez.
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
  // A store é declarada logo abaixo. Não tem problema: isso só roda quando uma chamada falha.
  onSessionExpired: () => store.dispatch(loggedOut()),
  saveTokens
})

const store = createAppStore({ api })

listenerMiddleware.startListening({ actionCreator: loggedOut, effect: clearCredentials })
```

O listener é o mesmo do [capítulo 8](08-comunicacao-entre-mini-apps.md#o-efeito-obrigatório-fica-no-host). Quando a renovação falha, a cadeia toda já está pronta:

1. O cliente chama `onSessionExpired`, e o host despacha `loggedOut`.
2. Cada slice volta para o `initialState` ([capítulo 8](08-comunicacao-entre-mini-apps.md#4-cada-mini-app-limpa-o-próprio-estado)).
3. O listener do host apaga o Keychain.
4. O `RootNavigator` vê `selectIsLoggedIn` falso e mostra o login ([capítulo 8](08-comunicacao-entre-mini-apps.md#5-o-host-troca-de-tela-sozinho)).

Ninguém escreveu código novo para o "token venceu e não deu para renovar". É o mesmo caminho do botão Sair.

**Por que o host entrega funções, e não o token:** o token muda a cada renovação. Com funções, o cliente sempre pede o atual, e quem decide onde ele fica continua sendo o host.

### 4. O `auth` salva os tokens no login

O `auth` não fala com o Keychain. Ele entrega os tokens ao cliente, que repassa para o host.

`mini-app-auth/src/ducks/login/login.thunks.ts` (o `submitLogin` do [capítulo 8](08-comunicacao-entre-mini-apps.md#3-o-auth-escreve-na-sessão-global), agora com os tokens):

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

**Por que sim:** os tokens vão da resposta do login direto para o Keychain, sem passar pela store. O `loggedIn` leva só o perfil.

**Por que a ordem importa:** o `loggedIn` faz o host trocar o login pelas abas, e as abas já começam a chamar a API. Os tokens precisam estar salvos antes.

## Ao abrir o app

Nada muda. O `loadProfile` que o host dispara na abertura ([capítulo 4](04-thunks-api.md#no-host-saudação-com-o-perfil-do-usuário)) passa pelo mesmo cliente. Se o access token salvo venceu enquanto o app estava fechado, a primeira chamada recebe 401, o cliente renova e repete. Se o refresh token também venceu, o usuário vai para o login.

## Mudou o quê? Precisa subir o `runtimeVersion`?

| Mudança | Sobe? | Por quê |
|---|---|---|
| A lógica de renovação ou o header no `createApi` | **Sim**, e APK novo | O SDK que roda é o do APK ([capítulo 5](05-versoes.md#uma-coisa-que-confunde-o-sdk-que-roda-é-o-do-apk)) |
| O caminho `/auth/refresh` ou o formato da resposta | **Sim**, e APK novo | Está dentro do `createApi` |
| O módulo `credentials` do host | APK novo | É código do host |
| O `submitLogin` ou as telas de login | Não | É código do `auth`, publicado no CDN |

Por isso vale deixar o cliente **pequeno e estável**: renovar no 401, uma renovação por vez, repetir uma vez só e, se falhar, fazer logout. O contrato com o backend (`/auth/refresh`, `{ accessToken, refreshToken }`) também quase nunca muda. O que muda com frequência, o fluxo de login, fica no `auth` e sai pelo CDN.

## Teste

O cliente é uma função simples sobre o `fetch`. O teste troca o `fetch` e passa funções de token em memória:

```ts
import { createApi, type Tokens } from '@my-org/sdk'

// Os tokens ficam numa variável, no lugar do Keychain.
let tokens: Tokens = { accessToken: 'old', refreshToken: 'r1' }

const storage = {
  getTokens: async () => tokens,
  onSessionExpired: jest.fn(),
  saveTokens: async (next: Tokens) => {
    tokens = next
  }
}

const reply = (status: number, body: unknown = {}) => ({ json: async () => body, ok: status < 400, status })

// O servidor de mentira: o refresh devolve tokens novos, e as outras rotas só aceitam o token novo.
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

Duas chamadas recebem 401 ao mesmo tempo, e o refresh acontece uma vez só. Para testar o logout, faça o `/auth/refresh` responder 401 e confira que o `onSessionExpired` foi chamado.

## Resumo

| Opção | Por que não / por que sim |
|---|---|
| Tratar o 401 em cada thunk | Repetido em todo lugar; um esquecido derruba o usuário; renovações em paralelo |
| Token na store | Visível no DevTools e para qualquer mini app |
| Renovar no `auth` | O `auth` pode nem estar carregado |
| SDK lendo o Keychain | Nativo no SDK; teste precisa de mock nativo |
| **Renovar no `createApi`, tokens no Keychain do host, falha vira `loggedOut`** | **Um lugar só, para todas as chamadas; o token nunca passa pela store** |
