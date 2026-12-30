# 8. Comunicação entre mini apps

A [regra de importação](01-arquitetura.md#a-regra-de-importação) diz que um mini app nunca importa de outro. Mas, cedo ou tarde, um mini app precisa que algo aconteça no estado de outro. Este capítulo usa um caso concreto, o logout, para mostrar o caminho certo e por que os caminhos mais óbvios dão errado.

## O caso

Dois mini apps:

- **`home`**: a tela inicial, com um botão **Sair**.
- **`auth`**: as telas de login. Hoje ele também guarda a sessão no próprio slice, `auth/session`, com um reducer `logout`.

`mini-app-auth/src/ducks/session/session.slice.ts` (como está hoje):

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

A pergunta: **como o botão do `home` despacha o `logout` que mora no `auth`?**

Resposta curta: não despacha. O `logout` não deveria morar no `auth`. O resto do capítulo explica o porquê e mostra onde ele mora.

## O que não fazer

Todas as opções abaixo "funcionam" no primeiro teste. Cada uma quebra de um jeito diferente depois.

### 1. Importar o duck do `auth` no `home`

```ts
// mini-app-home/src/screens/HomeScreen.tsx
import { logout } from '../../../mini-app-auth/src/ducks/session' // ❌
```

**Por que parece certo:** no monorepo, compila. O TypeScript até completa o nome.

**Por que não:**

- Fura a regra de importação do [capítulo 1](01-arquitetura.md#a-regra-de-importação). Com [repos separados](06-repos-separados.md), nem compila.
- O Rspack do `home` compila **uma cópia** do slice do `auth` dentro do bundle do `home`. Agora existem dois slices com o nome `auth/session`. O `injectInto` mantém o que entrou primeiro e só reclama no console em dev. Em produção, ninguém fica sabendo.
- O `home` fica preso ao `auth` do dia em que foi compilado. O time do `auth` renomeia a action ou muda o estado, publica, e o botão do `home` para de funcionar sem nenhum erro de build.

### 2. Expor o duck do `auth` pelo Module Federation

```js
// mini-app-auth/rspack.config.mjs
exposes: { './App': './src/App', './session': './src/ducks/session' } // ❌
```

```ts
// mini-app-home
const { logout } = await import('auth/session') // ❌
```

**Por que parece certo:** não fura a regra de importação no papel. O `home` não importa código-fonte do `auth`; ele carrega em runtime, como o host faz.

**Por que não:**

- Para sair, o `home` precisa baixar o `auth` do CDN. Sem internet, ou com o CDN fora, o botão Sair não funciona. Logout é justamente o que mais precisa funcionar sempre.
- O módulo exposto vira um contrato entre dois mini apps que publicam sozinhos. O `runtimeVersion` não cobre esse contrato: ele cobre APK + SDK ([capítulo 5](05-versoes.md)). Nada avisa quando o `auth` muda o que expõe.
- O `home` passa a ser remote e consumidor ao mesmo tempo, e cada mini app que fizer o mesmo cria mais uma aresta no grafo de dependências entre deploys.

### 3. Despachar a action pelo nome

```ts
dispatch({ type: 'auth/session/logout' }) // ❌
```

**Por que parece certo:** não importa nada. É só uma string. E de fato funciona, porque o reducer do `auth` casa pelo `type`.

**Por que não:**

- É um contrato que não está escrito em lugar nenhum. O time do `auth` não sabe que o `home` depende dessa string. Um rename quebra o `home` em silêncio.
- Sem tipo: o TypeScript não confere o `type` nem o `payload`.
- O `auth` pode nem estar carregado. Com a sessão salva, o app reabre direto nas abas e o `auth` não é baixado. O slice dele não está na store, e a action passa sem efeito: o botão Sair não faz nada.

Das três, esta é a mais perto da resposta certa: **uma action como contrato**. O que falta é o contrato morar num lugar que todo mundo importa e que tem versão: o SDK.

### 4. Um event emitter fora do Redux

```ts
DeviceEventEmitter.emit('logout') // ❌
```

**Por que parece certo:** é o jeito clássico de desacoplar quem avisa de quem reage.

**Por que não:**

- Cria um segundo canal de comunicação ao lado da store. O que passa por ele não aparece no Redux DevTools nem nos testes que criam a store ([capítulo 4](04-thunks-api.md#teste-do-thunk)).
- O nome do evento é uma string sem dono, com o mesmo problema da opção 3.
- O listener só existe se o `auth` já carregou, e com a sessão salva ele pode nem ter sido baixado (opção 3).

A store já é um barramento de eventos: toda action passa por todos os slices. Não precisa de outro.

### 5. O host passa um callback por props

```tsx
<HomeApp onLogout={() => store.dispatch(logout())} /> // ❌
```

**Por que parece certo:** o host conhece todo mundo, então ele faz a ponte.

**Por que não:** só empurra o problema. Agora quem precisa importar o `logout` do `auth` é o host, e host também não importa de mini app. Além disso, a prop vira parte do tipo em `remotes.d.ts` e precisa ser passada a cada mini app que tiver um botão Sair.

## A pergunta certa: de quem é a sessão?

O [capítulo 4](04-thunks-api.md#api-do-sdk-e-api-do-mini-app) decide onde o estado mora com a pergunta "quem usa esse dado?". Para a sessão:

| Quem | Usa a sessão para |
|---|---|
| `home` | Mostrar o nome e sair |
| `auth` | Entrar |
| `cards`, `investments`, ... | Limpar os dados do usuário ao sair |
| host | Decidir se mostra o login ou as abas |

Todo mundo usa. Então a sessão é **global**, e o duck dela mora no **SDK**, no `session` que o capítulo 4 já criou para o perfil.

O `auth` não perde nada: ele continua dono das **telas** de login e do estado delas (formulário, erro, passo do código por SMS). O que sai dele é o **dado** da sessão. Dono da tela e dono do dado podem ser pacotes diferentes.

**Por que sim:** o logout passa a ser API do SDK, com tipo e com versão. Qualquer mini app importa de `@my-org/sdk`, que é o único import permitido.

**Por que não deixar no `auth` e só expor:** é a opção 2 acima. O dado é de todos, então quem guarda é quem todos já carregam.

## A solução

### 1. O SDK define o contrato

`sdk/src/ducks/session/session.actions.ts`:

```ts
import { createAction } from '@reduxjs/toolkit'

import type { Profile } from './session.types'

// O fato: "o usuário entrou" e "o usuário saiu".
export const loggedIn = createAction<Profile>('session/loggedIn')
export const loggedOut = createAction('session/loggedOut')
```

`sdk/src/ducks/session/session.thunks.ts` (o `loadProfile` do capítulo 4, mais o `logout`):

```ts
import { createAppThunk } from '../../store/createAppThunk'
import { loggedOut } from './session.actions'
import type { Profile } from './session.types'

export const loadProfile = createAppThunk('session/profile/load', async (_: void, { extra }) => {
  return extra.api.get<Profile>('/me')
})

// O processo: avisar o servidor e, dê certo ou não, sair localmente.
export const logout = createAppThunk('session/logout', async (_: void, { dispatch, extra }) => {
  try {
    await extra.api.post('/logout')
  } finally {
    dispatch(loggedOut())
  }
})
```

Os exemplos deste capítulo usam um `post` no `createApi`, além do `get` do [capítulo 4](04-thunks-api.md#cliente-http-via-extraargument). O `createApi` completo, com o `post` e a renovação de token, está no [capítulo 9](09-renovacao-de-token.md#1-o-cliente-do-sdk-recebe-as-funções-de-token).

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

Três decisões aqui:

**Por que separar o fato (`loggedOut`) do processo (`logout`)?**

- O thunk `logout` é o **pedido**: chamar o servidor. Ele pode falhar (sem internet, token já vencido).
- A action `loggedOut` é o **fato**: a sessão acabou. É nela que os slices reagem.
- O `finally` garante o fato mesmo se o pedido falhar. O usuário tocou em Sair; ele precisa sair, com ou sem servidor.
- Outros caminhos também terminam a sessão: o servidor responde 401, o token expira. Eles despacham o mesmo `loggedOut`, e todo slice que já trata o logout trata esses casos de graça.

**Por que `createAction` num arquivo à parte, e não um reducer do slice?** O slice importa o `loadProfile` do arquivo de thunks (para o `extraReducers`). Se o thunk importasse a action do slice, os dois arquivos se importariam. Com as actions num arquivo próprio, slice e thunks importam de `session.actions.ts`, e não há ciclo.

**Por que `loggedIn` também?** O login é feito pelo `auth` (próxima seção), mas o resultado vai para a sessão global. O `auth` precisa de uma action do SDK para escrever ali, e é essa.

### 2. O `home` só despacha

`mini-app-home/src/screens/HomeScreen.tsx`:

```tsx
import { Button, Text, View } from 'react-native'

import { logout, selectProfile, useAppDispatch, useAppSelector } from '@my-org/sdk'

export const HomeScreen = () => {
  const dispatch = useAppDispatch()
  const profile = useAppSelector(selectProfile)

  return (
    <View>
      <Text>Olá, {profile?.name}!</Text>
      <Button onPress={() => dispatch(logout())} title="Sair" />
    </View>
  )
}
```

**Por que sim:** o `home` importa só do SDK. Ele não sabe quem reage ao logout, e não precisa saber. Se amanhã um mini app novo também limpar dados no logout, o `home` não muda.

### 3. O `auth` escreve na sessão global

`mini-app-auth/src/ducks/login/login.thunks.ts`:

```ts
import { createAppThunk, loggedIn, type Profile } from '@my-org/sdk'

import type { Credentials } from './login.types'

export const submitLogin = createAppThunk('auth/login/submit', async (credentials: Credentials, { dispatch, extra }) => {
  const profile = await extra.api.post<Profile>('/login', credentials)

  dispatch(loggedIn(profile))
})
```

O thunk `submitLogin` mora no `auth`, porque só ele chama o endpoint de login (a regra do [capítulo 4](04-thunks-api.md#api-do-mini-app)). O slice `auth/login` guarda o estado da tela: `pending`, erro, tentativas. O resultado, o perfil, vai para a sessão do SDK pelo `loggedIn`.

**Por que sim:** cada um guarda o que é seu. O `auth` é dono do formulário; o SDK é dono da sessão.

**Por que não mover o `submitLogin` para o SDK também:** ninguém além do `auth` faz login. Endpoint usado por um mini app só fica nele, e mudar esse endpoint não exige subir o `runtimeVersion`.

### 4. Cada mini app limpa o próprio estado

`mini-app-cards/src/ducks/cards/cards.slice.ts` (o slice do [capítulo 3](03-store-rtk-duck.md#o-mini-app-injeta-o-próprio-slice), com uma linha a mais):

```ts
import { loggedOut, rootReducer } from '@my-org/sdk'

const slice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadCards.pending, state => { state.status = 'loading' })
      // ... fulfilled e rejected como antes
      .addCase(loggedOut, () => initialState)
  },
  // ...
})
```

O mesmo vale para o slice `auth/login` e para qualquer slice com dado do usuário.

**Por que sim:**

- Toda action passa por todos os slices injetados. O `loggedOut` chega no `cards` sem que ninguém precise chamar o `cards`.
- Quem sabe o que limpar é o dono do slice. Só o `cards` sabe que a lista de cartões é do usuário e que um cache de bandeiras não é.
- Sem isso, o usuário B entra no mesmo aparelho e vê os cartões do usuário A até a lista recarregar.

**E se o `cards` ainda não carregou?** Então o slice dele não está na store, e não há nada para limpar. O reducer só precisa existir quando o estado existe, e os dois chegam juntos, no `injectInto`.

#### Por que não resetar a store inteira

Dá para embrulhar o reducer raiz e devolver `undefined` no logout, o que zera todos os slices de uma vez:

```ts
// ❌ como padrão: no logout, todo slice volta para o initialState
const appReducer = (state: RootState | undefined, action: Action) => {
  if (loggedOut.match(action)) {
    return rootReducer(undefined, action)
  }

  return rootReducer(state, action)
}
```

| | Cada slice trata o `loggedOut` | Reset da store inteira |
|---|---|---|
| Quem decide o que limpa | O dono do slice | O SDK, por todos |
| Preferências, idioma, tema | Ficam (o slice não trata o `loggedOut`) | Somem |
| Mini app que precisa manter algo | Não trata, ou trata só uma parte | Não tem como |
| Ver no código o que acontece no logout | Uma linha em cada slice | Escondido no reducer raiz |

O reset total parece mais seguro porque ninguém esquece. Mas ele apaga coisas que deveriam ficar e tira a decisão de quem conhece o dado. Para não esquecer, use o checklist do [capítulo 10](10-regras-checklist.md).

### 5. O host troca de tela sozinho

Ninguém chama `navigate('Login')` depois do logout. O host olha a sessão e renderiza o que corresponde.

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

O `AuthTab` carrega o `auth/App` no mesmo molde do `CardsTab` do [capítulo 1](01-arquitetura.md#o-host-carrega-com-import), com `lazy`, `Suspense` e `ErrorBoundary`. O `MainTabs` é o navigator de abas do capítulo 1.

**Por que sim:**

- O `home` não precisa conhecer a tela de login, que é do `auth`.
- Trocar a árvore desmonta as abas. Quando o próximo usuário entra, cada tela monta de novo e carrega os próprios dados.
- É o padrão de fluxo de autenticação que a doc do React Navigation recomenda: telas diferentes conforme o estado, e não um `navigate` depois do logout.

### 6. Efeitos colaterais: listener middleware

Reducer só muda estado. Algumas coisas do logout não são estado: apagar o token do Keychain/Keystore, limpar um cache em disco, mandar um evento de analytics. Para isso, o Redux Toolkit tem o **listener middleware**: ele roda uma função quando uma action passa.

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore, createListenerMiddleware } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { rootReducer } from './rootReducer'

export const createAppStore = ({ api }: { api: Api }) => {
  // Criado dentro da fábrica: uma instância por store, como a própria store.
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

**Por que o middleware é criado dentro da fábrica?** Pela mesma razão da store ([capítulo 3](03-store-rtk-duck.md#a-store-mora-no-sdk-e-aceita-slices-injetados)): uma instância no módulo seria compartilhada entre stores de teste, e duplicada se o SDK fosse avaliado duas vezes.

**Por que `addListener` em vez de `listener.startListening`?** O `startListening` precisa da instância do middleware, que fica presa dentro da fábrica. O `addListener` é uma action: quem tem o `dispatch` registra um listener. O host e os mini apps têm o `dispatch`, e só ele.

#### O efeito obrigatório fica no host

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

O `clearCredentials` é a função do host que apaga o token do Keychain/Keystore. O módulo inteiro está no [capítulo 9](09-renovacao-de-token.md#3-o-host-liga-o-cliente-ao-keychain-e-ao-loggedout).

**Por que no host:** o Keychain é nativo, e nativo é do host (regra 1 do [capítulo 10](10-regras-checklist.md)). E o host está sempre carregado. Um efeito que **precisa** acontecer em todo logout não pode depender de um mini app estar na memória.

#### O efeito opcional pode ficar no mini app

`mini-app-cards/src/App.tsx`:

```tsx
import { useEffect } from 'react'

import { addAppListener, loggedOut, useAppDispatch } from '@my-org/sdk'

import { clearCardImagesCache } from './cache/cardImages'
import { CardsScreen } from './screens/CardsScreen'

const App = () => {
  const dispatch = useAppDispatch()

  useEffect(() => {
    // O dispatch devolve a função que remove o listener.
    return dispatch(addAppListener({ actionCreator: loggedOut, effect: clearCardImagesCache }))
  }, [dispatch])

  return <CardsScreen />
}

export default App
```

**Por que no `useEffect`:** o mini app não tem a instância da store, só o `dispatch` do contexto. E o `useEffect` remove o listener quando o mini app desmonta, então ele não fica duplicado a cada vez que a aba monta.

**O limite:** o listener só existe depois que o usuário abriu a aba. Se ele nunca abriu o `cards`, o cache também não foi criado, e não há nada para limpar. Se o efeito precisar rodar mesmo assim, ele não é opcional: vai para o host.

## Do toque no Sair até a tela de login

Juntando as peças, o que acontece quando o usuário toca em Sair:

1. O `home` despacha `logout()`.
2. O thunk chama o `/logout` e, no `finally`, despacha `loggedOut`.
3. O slice `session` volta para `profile: null`. Cada mini app que trata o `loggedOut` zera o próprio slice.
4. O listener do host apaga o token do Keychain.
5. No `RootNavigator`, o `useAppSelector(selectIsLoggedIn)` muda de `true` para `false`, e o componente renderiza de novo.
6. Agora o `isLoggedIn ? <MainTabs /> : <AuthTab />` escolhe o `AuthTab`. As abas desmontam, e o `auth` carrega.

Ninguém chamou `navigate('Login')`. É a mesma mecânica de um `useAppSelector` que troca um texto na tela, só que aplicada à árvore inteira de navegação.

O login é o mesmo caminho, ao contrário: o `auth` despacha `loggedIn(profile)`, o `selectIsLoggedIn` vira `true`, e o host troca o `AuthTab` pelas `MainTabs`. O `auth` não sabe que existem abas, e o `home` não sabe que existe uma tela de login.

Duas coisas que confundem:

- **A sessão zerada não causa o logout. Ela é o logout.** Quem decide se o usuário está logado é só o slice `session`. O resto (Keychain, slices, tela) reage a ele.
- **Zerar o slice do `auth` não desloga ninguém.** O slice `auth/login` guarda só o estado da tela de login. A sessão não é dele; ele escreve nela pela action `loggedIn` do SDK.

## Quem ouve o quê: evento, estado e as ferramentas do Redux

Até aqui apareceram várias peças: action, `addCase`, thunk, listener, seletor. Esta seção junta tudo e responde duas perguntas: **para que serve cada uma** e **por que um mini app não consegue ouvir outro**.

### Uma comparação: o condomínio

Pense no app como um condomínio:

| No condomínio | No app | No logout |
|---|---|---|
| O prédio: portaria, elevador, luz | O **host** | Cria a store, tem o Keychain |
| O regulamento, com a lista de avisos que existem | O **SDK** | Define o aviso `loggedOut` |
| Os apartamentos | Os **mini apps** | `home`, `auth`, `cards` |
| Um aviso no alto-falante: toca uma vez, ouve quem está em casa | Uma **action** | "O morador saiu" (`loggedOut`) |
| O mural da portaria: mostra como as coisas estão agora | O **estado** | `profile: null` |
| Cada apartamento arruma a própria casa quando ouve o aviso | Um **reducer** (`addCase`) | O `cards` esvazia a lista |
| O zelador faz uma tarefa quando ouve um aviso | Um **listener** | Apagar o token do Keychain |
| O síndico com uma lista de tarefas: liga para empresas, olha o mural e no fim faz o aviso | Um **thunk** | O `logout` chama o servidor e despacha `loggedOut` |
| Olhar o mural | Um **seletor** (`useAppSelector`) | O host vê que ninguém está logado e mostra o login |

Dois detalhes da comparação valem para o resto da seção:

- **Um apartamento não bate na porta do outro.** Ele usa o alto-falante, e só com os avisos do regulamento.
- **Quem chega depois não ouviu o aviso, mas pode ler o mural.**

### Para que serve cada coisa

| Peça | Responde a | Pode | Não pode | No logout |
|---|---|---|---|---|
| **Action** | "O que aconteceu?" | Ser despachada por qualquer pacote que importe do SDK | Ter lógica: é só `{ type, payload }` | `loggedOut` |
| **Reducer** (`addCase`) | "Como o **meu** estado fica depois disso?" | Calcular o estado novo, usando funções puras do duck | Despachar, chamar API, rodar efeito, ser `async` | O `cards` volta ao `initialState` |
| **Thunk** | "O que fazer, em que ordem e com que condição?" | Ler o estado, chamar a API, decidir, despachar actions | Ser ouvido por um reducer: é uma função, não um evento | O `logout` |
| **Listener** | "Aconteceu X. Que efeito eu rodo?" | Rodar efeitos `async` e despachar actions | Ouvir o que aconteceu antes de ser registrado | Apagar o Keychain |
| **Seletor** + `useAppSelector` | "Como está agora?" | Ler o estado e renderizar de novo quando ele muda | Saber que um evento aconteceu | O `RootNavigator` mostra o login |

### Por que um mini app não consegue ouvir outro

Três motivos, do mais prático ao mais importante:

1. **Para ouvir uma action, é preciso importá-la, e mini app não importa de outro mini app** ([capítulo 1](01-arquitetura.md#a-regra-de-importação)). O `addCase(logout, ...)` do `cards` precisaria de um `import` do `auth`. A saída de escrever o `type` na mão é o contrato invisível da [opção 3](#3-despachar-a-action-pelo-nome).
2. **O outro pode nem estar carregado.** Mini apps são baixados quando o usuário abre a aba. Uma action definida dentro do `auth` só existe depois que o `auth` é baixado.
3. **Ninguém precisa ouvir ninguém.** Todos falam com a mesma store. Quem avisa despacha uma action do SDK, e quem quer saber ouve essa action. Nenhum dos dois sabe que o outro existe.

```
mini app home ── dispatch(logout()) ──► store ──► reducer do session   (zera o perfil)
                                          ├────► reducer do cards     (zera os cartões)
                                          ├────► listener do host     (apaga o Keychain)
                                          └────► useAppSelector       (o host mostra o login)
```

O `home` não sabe quem ouve. O `cards` não sabe quem avisou. Os dois só conhecem o SDK. Por isso, quando um mini app precisa avisar os outros de algo novo, o primeiro passo é **criar a action no SDK**. Isso é um export novo, então pede um `runtimeVersion` novo ([capítulo 5](05-versoes.md#quando-subir)).

### O thunk organiza, o reducer só arruma

O reducer não pode despachar nem chamar a API, mas o thunk pode. É no thunk que ficam as regras de "quando" e "se":

```ts
// mini-app-cards/src/ducks/cards/cards.thunks.ts
export const blockCard = createAppThunk('cards/block', async (cardId: string, { dispatch, getState, extra }) => {
  const card = selectCardById(getState(), cardId)

  // Regra: não bloqueia um cartão que já está bloqueado.
  if (card?.status === 'blocked') {
    return
  }

  await extra.api.post(`/cards/${cardId}/block`)

  // Depois de bloquear, recarrega a lista.
  dispatch(loadCards())
})
```

Nem toda regra de negócio vai no thunk. Depende do tipo:

| Tipo de regra | Exemplo | Onde fica |
|---|---|---|
| Cálculo sobre os dados | Ordenar, agrupar, escolher o destaque | Função pura no duck, usada no reducer ou num `createSelector` ([capítulo 4](04-thunks-api.md#regra-de-negócio-fica-no-duck)) |
| Quando chamar, em que ordem, com que condição | "Não bloqueia duas vezes", "depois de bloquear, recarrega" | Thunk |
| Efeito quando algo acontece | "Quando sair, apaga o cache" | Listener |

#### Action é aviso, não ordem

Um erro comum é o thunk sair mandando cada pacote fazer a sua parte:

```ts
// ❌ o thunk dá uma ordem para cada um
export const logout = createAppThunk('session/logout', async (_: void, { dispatch }) => {
  dispatch(resetSession())
  dispatch(resetCards()) // importado do mini app cards?
  dispatch(resetInvestments()) // e quando nascer um mini app novo?
})
```

```ts
// ✅ o thunk dá um aviso, e cada um decide o que fazer
export const logout = createAppThunk('session/logout', async (_: void, { dispatch, extra }) => {
  try {
    await extra.api.post('/logout')
  } finally {
    dispatch(loggedOut())
  }
})
```

**Por que não a versão ❌:** o SDK teria que conhecer todos os mini apps, e ele não pode importar deles. E cada mini app novo obrigaria a mudar o thunk.

**Por que sim a versão ✅:** o guia de estilo do Redux recomenda modelar actions como **eventos** ("o usuário saiu"), e não como **comandos** ("zere os cartões"). Um evento pode ser ouvido por quantos reducers precisarem. Um mini app novo reage ao logout com um `addCase`, sem ninguém mexer no `logout`.

### A armadilha: quem chega depois perde o aviso

Imagine um duck `featureFlags` no SDK, carregado pelo host na abertura do app com o thunk `fetchFeatureFlags`. Parece natural o `cards` ouvir esse thunk para mostrar um "carregando":

```ts
// ❌ mini-app-cards: copia o "carregando" de outro duck
builder
  .addCase(fetchFeatureFlags.pending, state => {
    state.status = 'loading'
  })
  .addCase(fetchFeatureFlags.fulfilled, state => {
    state.status = 'idle'
  })
```

O problema aparece na ordem real das coisas:

```
1. o app abre, e o host despacha fetchFeatureFlags
2. pending   → o slice do cards ainda não existe (ninguém abriu a aba)
3. o usuário abre a aba Cartões, e o slice do cards é injetado
4. fulfilled → o cards vê só este, sem ter visto o pending
```

Na comparação do condomínio: o aviso tocou antes de o morador chegar. Dependendo de quando a aba abre, o `cards` mostra a tela cedo demais ou fica em "carregando" para sempre. E agora existem **dois** "carregando" para a mesma coisa, que vão acabar discordando.

**O certo é ler o mural.** "As flags estão carregando?" é uma pergunta sobre **agora**, então a resposta vem do estado:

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

Funciona em qualquer ordem: se a aba abriu antes, durante ou depois do carregamento, o seletor devolve a situação real.

E se o `cards` precisar **fazer** algo quando as flags chegarem, como carregar os cartões de um endpoint que depende de uma flag? O gatilho continua sendo o estado, num `useEffect`:

```tsx
const flagsStatus = useAppSelector(selectFeatureFlagsStatus)
const useNewApi = useAppSelector(selectUseNewCardsApi)

useEffect(() => {
  if (flagsStatus === 'success') {
    dispatch(loadCards({ useNewApi }))
  }
}, [dispatch, flagsStatus, useNewApi])
```

**E por que o `loggedOut` não cai nessa armadilha?** Porque o `addCase` dele só **apaga o próprio dado**. Se o `cards` não existia quando o logout aconteceu, ele também não tinha dado para apagar. Quando for injetado, começa no `initialState`, que é o estado certo depois de um logout. Perder esse aviso não deixa ninguém com informação errada.

### A regra de bolso

| Quero... | Ferramenta | Exemplo |
|---|---|---|
| Mudar o **meu** estado porque algo aconteceu | `addCase` de uma action do SDK | `loggedOut` → zera os cartões |
| Saber como **está** algo que não é meu | Seletor do SDK | As flags estão carregando? O usuário está logado? |
| Fazer algo porque o estado **está** de um jeito | `useEffect` lendo o seletor | Flags prontas → carrega os cartões |
| Fazer algo porque um evento **aconteceu** | `addAppListener` | Saiu → apaga o cache de imagens |
| Organizar chamadas e regras de "quando" e "se" | Thunk | Bloquear o cartão só se não estiver bloqueado |

Para escolher entre `useEffect` e listener: se a condição se escreve olhando **só o estado** ("as flags estão prontas"), use `useEffect`. Se ela é "**quando** X acontecer" ("o usuário acabou de sair"), use listener. Olhando só o estado, `profile: null` pode ser "saiu agora" ou "nunca entrou". Só o evento diz qual dos dois.

E a proibição que vale para tudo: **reducer nunca despacha, nunca chama a API e nunca roda efeito.** O DevTools re-executa as actions quando você volta no tempo, e cada teste cria uma store nova. Um efeito dentro do reducer rodaria de novo nesses casos.

## Mudou o quê? Precisa subir o `runtimeVersion`?

| Mudança | Sobe? | Por quê |
|---|---|---|
| Criar `loggedIn`, `loggedOut`, `logout`, `selectIsLoggedIn` e `addAppListener` no SDK | **Sim** | Export novo no SDK ([capítulo 5](05-versoes.md#quando-subir)) |
| Adicionar o listener middleware no `createAppStore` | **Sim** | Muda a store que o APK cria |
| Mover a sessão do slice `auth/session` para o `session` do SDK | **Sim** | Muda a forma da store raiz |
| Um mini app passa a tratar `loggedOut` no próprio slice | Não | O SDK já exporta a action |
| O `home` passa a despachar `logout` | Não | O SDK já exporta o thunk |
| Mudar o endpoint de login no `submitLogin` | Não | É endpoint do `auth` |

Se a sessão já morava no `auth`, a mudança vai junto com um `runtimeVersion` novo: o SDK ganha a sessão, o `auth` da pasta nova deixa de ter o slice `auth/session`, e o `home` da pasta nova passa a importar o `logout` do SDK. O APK antigo continua lendo a pasta antiga, com o arranjo antigo, até sair de circulação.

## Teste

Como no [capítulo 4](04-thunks-api.md#teste-do-thunk), uma store nova por teste:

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

O teste não chama o `home` nem o `auth`. Ele confere o contrato: depois do `loggedOut`, nenhum dado do usuário fica na store.

## A regra de bolso para outros casos

O logout é um exemplo. Os mesmos caminhos servem para outras conversas entre mini apps:

| Um mini app quer... | Caminho | Exemplo |
|---|---|---|
| Avisar que algo aconteceu | Action no SDK; quem se importa trata no próprio slice | Logout, troca de conta, troca de idioma |
| Ler um dado de outro | O dado é global: duck e seletor no SDK | O `home` mostra o total da fatura do `cards` |
| Disparar um efeito que não é estado | Listener registrado por quem faz o efeito | Apagar cache, analytics |
| Abrir a tela de outro | Navegação do host, com os nomes de rota exportados pelo SDK | O `home` abre a aba de cartões |

Na última linha, o mini app chama `navigation.navigate(routes.cards)`, com `routes` vindo do SDK. O React Navigation sobe a ação até o navigator do host, que é quem tem a rota.

Para escolher entre `addCase`, listener, `useEffect` e seletor, veja [Quem ouve o quê](#quem-ouve-o-quê-evento-estado-e-as-ferramentas-do-redux).

E o que nunca muda: **o mini app importa só do SDK.** Se a comunicação parece exigir importar outro mini app, a pergunta é "o que daqui é global?". A resposta vai para o SDK.

## Resumo

| Opção | Funciona hoje? | Por que não / por que sim |
|---|---|---|
| Importar o duck do `auth` | No monorepo, sim | Duas cópias do slice, quebra no próximo deploy do `auth` |
| Expor o duck pelo Module Federation | Com internet, sim | Logout depende do CDN; contrato sem versão |
| Despachar pela string do `type` | Se o `auth` carregou | Contrato invisível, sem tipo |
| Event emitter | Se o `auth` carregou | Segundo canal fora da store e dos testes |
| Callback do host | Sim | O host passa a importar de mini app |
| **Sessão no SDK + `loggedOut` + cada slice limpa o seu** | **Sim** | **Contrato tipado e versionado; ninguém conhece ninguém** |
