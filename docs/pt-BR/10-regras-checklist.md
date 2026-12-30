# 10. Regras e checklist

## Regras

1. Só o host tem código nativo, cria a store e renderiza o `<Provider>`.
2. Mini app importa só do SDK.
3. Toda lib usada por host e mini app está na lista de singletons, com subcaminhos.
4. Host `eager: true`, mini app `eager: false`, `requiredVersion` = versão instalada.
5. SDK exporta fábricas (`createAppStore`, `createApi`), não instâncias.
6. Estado de mini app entra por `slice.injectInto(rootReducer)`, com nome prefixado.
7. API só em thunk, dentro do duck do dono.
8. Seletor derivado usa `createSelector`.
9. Mudou API do SDK, nativo ou forma da store raiz → sobe o `runtimeVersion`.
10. Carregue mini apps com `lazy(() => import('cards/App'))` + `Suspense` + `ErrorBoundary` no host, para falha de rede não derrubar o app.
11. Mini app fala com outro pelo SDK: action, seletor ou listener. Nunca importa, expõe ou despacha pelo nome o duck de outro ([capítulo 8](08-comunicacao-entre-mini-apps.md)).
12. Token só no cliente HTTP do SDK e no Keychain do host, nunca na store. A renovação mora no `createApi` ([capítulo 9](09-renovacao-de-token.md)).

## Checklist antes do merge

- [ ] Algum import de mini app aponta para o host ou outro mini app?
- [ ] Lib nova usada em mais de um pacote entrou em `shared-deps.json`?
- [ ] Lib nova tem código nativo? Então entrou no host e o `runtimeVersion` subiu.
- [ ] Mudou a versão de alguma lib de `shared-deps.json`? Então o `runtimeVersion` subiu.
- [ ] O slice novo tem nome prefixado e é injetado, não adicionado no host?
- [ ] Algum componente chama `fetch`?
- [ ] Algum seletor cria array/objeto novo sem `createSelector`?
- [ ] Algum componente lê `state.<slice>` direto, em vez de usar o seletor do duck?
- [ ] Dado global é carregado pelo host e só lido pelos mini apps?
- [ ] Algum mini app despacha uma action de outro mini app, por import ou pela string do `type`?
- [ ] O slice novo guarda dado do usuário? Então ele trata o `loggedOut`.
- [ ] Algum thunk trata o 401 ou renova o token sozinho?
- [ ] Algum slice guarda token?
- [ ] Efeito que precisa rodar em todo logout (token, Keychain) está no host, e não num mini app?
- [ ] Algum arquivo do SDK usa `@/` em vez de import relativo?
- [ ] Algum alias aponta para a pasta de outro pacote?
- [ ] (Repos separados) O mini app usa a versão exata do SDK e das `peerDependencies` dele?

## Erros comuns e causa

| Sintoma | Causa provável |
|---|---|
| `could not find react-redux context value` | `react-redux` não é singleton, ou mini app criou o próprio `<Provider>` |
| `Invalid hook call` | duas cópias de `react` |
| Estado do mini app some ao reabrir | slice injetado com o mesmo nome por outro mini app |
| Funciona em dev, quebra em produção | `requiredVersion` não definido (ninguém avisa que a versão divergiu) |
| Depois do logout, o próximo usuário vê dados do anterior | O slice do mini app não trata o `loggedOut` |
| Botão Sair não faz nada depois de reabrir o app | O logout mora num mini app que não foi carregado |
| Usuário cai no login sem motivo quando várias telas carregam juntas | Renovações em paralelo com refresh token rotativo |
| App instalado quebra após deploy de mini app | API do SDK mudou sem subir `runtimeVersion` |
| Aba do mini app cai no `ErrorBoundary` só no emulador Android, em dev | Faltou `adb reverse tcp:<porta> tcp:<porta>` para a porta do mini app |
