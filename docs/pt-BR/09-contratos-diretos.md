# 9. Contratos diretos entre mini apps

No [capítulo 8](08-comunicacao-entre-mini-apps.md), o contrato do logout mora no SDK, porque a sessão é de todo mundo. Mas nem todo aviso é assim. Às vezes um mini app só quer dizer "isto aconteceu aqui; quem quiser, escuta". Este capítulo mostra esse caso: **um mini app conversando com outro sem que o SDK saiba do assunto**.

## O caso

Dois mini apps:

- **`catalog`**: a vitrine de produtos. Quando um preço muda, ele avisa.
- **`cart`**: o carrinho. Quando ouve o aviso, atualiza o preço do item e recalcula o frete.

A doc do `catalog` diz:

> **Eventos que eu disparo**
>
> | Evento | Quando | `payload` |
> |---|---|---|
> | `catalog/NEW_PRICE` | Depois que o preço de um produto muda | `{ productId: string, price: number }` |
>
> Quer saber quando um preço muda? Escute `catalog/NEW_PRICE`.

Ninguém mais precisa saber disso. O SDK e o host não conhecem o `catalog/NEW_PRICE`. O `cart` escuta porque quer; um mini app que não se importa com preço nem fica sabendo que o evento existe.

## Contrato no SDK ou contrato direto?

| | Contrato no SDK ([capítulo 8](08-comunicacao-entre-mini-apps.md)) | Contrato direto (este capítulo) |
|---|---|---|
| Exemplo | `loggedOut` | `catalog/NEW_PRICE` |
| De quem é | De todos: o dado é global | Do mini app que dispara |
| Onde está escrito | No código do SDK, com tipo | Na doc do mini app que dispara |
| Quem precisa ouvir | Muita gente, às vezes obrigatoriamente | Quem quiser; quem não quiser, ignora |
| Se alguém perder o aviso | Pode ficar com dado errado: o contrato tem que ser garantido | Tudo bem: quem não estava lá não precisava |
| Mudar pede `runtimeVersion` | Sim | Não: basta publicar os mini apps |
| Quem garante que não quebra | O `runtimeVersion` | O time do mini app que dispara |

A regra de bolso: **se o assunto é de todos, o contrato vai para o SDK. Se o assunto é de um mini app, e os outros só ouvem se quiserem, é um contrato direto.**

## O que fica onde

| Pacote | O que tem | Sabe do `catalog/NEW_PRICE`? |
|---|---|---|
| SDK | A instância do `listenerMiddleware`, instalada no `createAppStore` ([capítulo 8](08-comunicacao-entre-mini-apps.md#6-efeitos-colaterais-listener-middleware)) | Não |
| Host | Chama o `createAppStore`, como sempre | Não |
| `catalog` | O `createAction` do evento e o `dispatch` | Sim: é quem dispara |
| `cart` | Um `addCase` e um `startListening` com a string do evento | Sim: é quem escuta |

O SDK participa só como o **canal**: a store e o listener middleware, que já existem para qualquer action. Ele não guarda nada sobre o evento.

## O `catalog` dispara

A action fica **dentro do `catalog`**. Nenhum outro pacote importa esse arquivo: o que os outros conhecem é a string e o formato que a doc promete.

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

  dispatch(newPrice(input)) // o aviso
})
```

**Por que um `dispatch`:** no Redux, disparar um evento **é** despachar uma action. É a única porta de entrada da store, e é por isso que o evento passa por todos os reducers e listeners, e aparece no Redux DevTools.

**Por que um `createAction` dentro do `catalog`:** dá tipo para o próprio `catalog` e deixa o nome do evento escrito num lugar só. Para os outros, nada muda: o que vale é a string.

**Por que o evento é um aviso, e não uma ordem:** o `catalog` diz "o preço mudou", e não "carrinho, recalcule o frete". Ele não sabe quem escuta nem o que cada um faz. Um mini app novo pode passar a ouvir sem que o `catalog` mude uma linha.

## O `cart` escuta

O `cart` escreve, uma vez, o formato que a doc do `catalog` promete:

`mini-app-cart/src/ducks/cart/cart.events.ts`:

```ts
// O que a doc do catalog promete para o catalog/NEW_PRICE.
export const NEW_PRICE = 'catalog/NEW_PRICE'

export type NewPrice = { productId: string; price: number }
```

### Para mudar o próprio estado: `addCase`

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

**Por que sim:** o reducer do `cart` recebe toda action da store. O `addCase` com a string pega a do `catalog`. Não precisa de inscrição, de componente nem de `dispatch`.

### Para executar algo: `startListening`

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
import './cart.listeners' // inscreve quando o duck carrega

export { addItem, selectCartItems } from './cart.slice'
```

**Por que sim:** a inscrição fica no topo do arquivo e acontece uma vez, quando o duck do `cart` carrega. Ela não depende de uma tela estar montada.

**Por que aparece um `dispatch` aqui:** ele não é a inscrição. É o `cart` disparando o **próprio** thunk, que é o "executar algo". Se o efeito fosse apagar um cache ou mandar um analytics, não teria `dispatch` nenhum.

### O que acontece em runtime

```
catalog: dispatch(newPrice({ productId, price }))
  └─ listenerMiddleware (SDK) deixa passar
       ├─ reducers: o addCase do cart atualiza o preço do item
       └─ depois, o startListening do cart roda o effect → recalculateShipping
```

## Por que isso não é a opção 3 do capítulo 8

O [capítulo 8](08-comunicacao-entre-mini-apps.md#3-despachar-a-action-pelo-nome) marca com ❌ o `home` despachar `'auth/session/logout'` pela string. A mecânica é a mesma daqui. A diferença está no que a string carrega:

| | O `logout` pela string (❌) | O `catalog/NEW_PRICE` (✅) |
|---|---|---|
| O que é | Um comando para mudar a sessão de todos | Um aviso de algo que aconteceu no `catalog` |
| Está escrito | Em lugar nenhum | Na doc do `catalog` |
| Quem é o dono | O `auth`, que nem sabia que o `home` dependia dele | O `catalog`, que publicou o evento de propósito |
| Se ninguém ouvir | O botão Sair não faz nada | Nada de errado: ouvir é opcional |

## Versão: sem `runtimeVersion`, o cuidado é do dono

O `catalog` e o `cart` publicam no CDN quando quiserem, e o `runtimeVersion` não cobre esse contrato. Então um `catalog` novo pode rodar com um `cart` antigo. O time do `catalog` cuida disso com as mesmas regras de uma API pública:

| Mudança no evento | Pode? | Como |
|---|---|---|
| Adicionar um campo no `payload` | Sim | Quem não usa, ignora |
| Renomear o evento ou um campo | Com cuidado | Disparar o antigo **e** o novo por um tempo, e avisar na doc |
| Remover o evento ou um campo | Com cuidado | Marcar como obsoleto na doc antes, e só remover quando ninguém mais ouvir |

## Os limites

**O `cart` só ouve depois de carregado.** O `addCase` e o `startListening` passam a existir quando o duck do `cart` é baixado. Um `catalog/NEW_PRICE` disparado antes disso o `cart` não ouve. Para um aviso opcional, tudo bem: quando o `cart` carregar, ele busca os preços atuais. Se o `cart` precisar saber do preço mesmo abrindo depois, o preço não é um evento, é um **estado**, e precisa morar onde o `cart` consiga ler.

**O `payload` chega sem tipo.** O TypeScript não sabe o formato de uma action que veio de outro pacote pela string. Por isso o `cart` escreve o `NewPrice` uma vez, copiando o que a doc do `catalog` promete.

**Coloque o nome do dono no evento.** `catalog/NEW_PRICE`, e não só `NEW_PRICE`. Fica claro de quem é o evento, e dois mini apps não criam o mesmo nome por acidente. É a mesma regra dos nomes de slice do [capítulo 3](03-store-rtk-duck.md#nomes-de-slice).

## Teste

O teste do `cart` não precisa do `catalog`. Ele despacha o evento do jeito que a doc do `catalog` descreve:

```ts
import { createAppStore } from '@my-org/sdk'

import { addItem, selectCartItems } from '../ducks/cart' // o import também registra o listener

const api = { get: jest.fn(), post: jest.fn() }
const store = createAppStore({ api })

store.dispatch(addItem({ price: 1000, productId: 'abc' }))
store.dispatch({ type: 'catalog/NEW_PRICE', payload: { price: 1990, productId: 'abc' } })

expect(selectCartItems(store.getState())[0].price).toBe(1990)
```

Se esse teste passa, o `cart` cumpre a parte dele do contrato. Se o `catalog` mudar o evento sem avisar, é a doc dele que está errada, e não o teste do `cart`.

## Resumo

| Pergunta | Resposta |
|---|---|
| O SDK sabe do evento? | Não. Ele só fornece a store e o `listenerMiddleware` |
| Quem dispara | O dono do assunto, com `dispatch`, e documenta o evento |
| Quem escuta | Quem quiser: `addCase` para mudar o próprio estado, `startListening` para executar algo |
| Onde fica a inscrição | No topo de um arquivo do duck, nunca num componente |
| Quem garante que não quebra | O time de quem dispara, como numa API pública |
| Quando não usar | Quando o assunto é de todos, ou quando perder o aviso deixa alguém com dado errado: aí o contrato vai para o SDK |
