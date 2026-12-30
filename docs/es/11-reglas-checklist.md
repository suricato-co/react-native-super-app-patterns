# 11. Reglas y checklist

## Reglas

1. Solo el host tiene código nativo, crea la store y renderiza el `<Provider>`.
2. La mini app importa solo del SDK.
3. Toda lib usada por el host y la mini app está en la lista de singletons, con sus subrutas.
4. Host `eager: true`, mini app `eager: false`, `requiredVersion` = versión instalada.
5. El SDK exporta fábricas (`createAppStore`, `createApi`), no instancias. La excepción es el `listenerMiddleware`, una instancia en el módulo para que todos se suscriban ([capítulo 8](08-comunicacion-entre-mini-apps.md#6-efectos-secundarios-listener-middleware)).
6. El estado de la mini app entra por `slice.injectInto(rootReducer)`, con nombre prefijado.
7. La API solo en un thunk, dentro del duck del dueño.
8. Un selector derivado usa `createSelector`.
9. Si cambió la API del SDK, lo nativo o la forma de la store raíz → sube el `runtimeVersion`.
10. Carga las mini apps con `lazy(() => import('cards/App'))` + `Suspense` + `ErrorBoundary` en el host, para que una falla de red no tumbe la app.
11. Una mini app nunca importa ni expone el duck de otra. Tema de todos: contrato en el SDK ([capítulo 8](08-comunicacion-entre-mini-apps.md)). Tema de una sola mini app: evento documentado por quien lo dispara ([capítulo 9](09-contratos-directos.md)).
12. El token solo vive en el cliente HTTP del SDK y en el Keychain del host, nunca en la store. La renovación vive en el `createApi` ([capítulo 10](10-renovacion-de-token.md)).
13. Un reducer solo calcula el estado. Las reglas de "cuándo" y "si" van en el thunk. Un efecto cuando algo pasa va en un listener, registrado con `listenerMiddleware.startListening` al inicio de un archivo del duck, nunca en un componente.

## Checklist antes del merge

- [ ] ¿Algún import de una mini app apunta al host u otra mini app?
- [ ] ¿Una lib nueva usada en más de un paquete entró en `shared-deps.json`?
- [ ] ¿Una lib nueva tiene código nativo? Entonces entró en el host y el `runtimeVersion` subió.
- [ ] ¿Cambió la versión de alguna lib de `shared-deps.json`? Entonces el `runtimeVersion` subió.
- [ ] ¿El slice nuevo tiene nombre prefijado y se inyecta, no se agrega en el host?
- [ ] ¿Algún componente llama a `fetch`?
- [ ] ¿Algún selector crea un array/objeto nuevo sin `createSelector`?
- [ ] ¿Algún componente lee `state.<slice>` directo, en vez de usar el selector del duck?
- [ ] ¿El dato global lo carga el host y las mini apps solo lo leen?
- [ ] ¿Alguna mini app importa la action de otra, o escucha por el string un evento que no está en la documentación de quien lo dispara?
- [ ] ¿Algún listener se registra dentro de un componente?
- [ ] ¿El evento nuevo de una mini app está en su documentación, con el nombre del dueño (`catalog/...`) y el formato del `payload`?
- [ ] ¿El slice nuevo guarda datos del usuario? Entonces maneja el `loggedOut`.
- [ ] ¿Algún thunk maneja el 401 o renueva el token por su cuenta?
- [ ] ¿Algún slice guarda un token?
- [ ] ¿Algún reducer despacha una action, llama a la API o corre un efecto?
- [ ] ¿Alguna mini app copia en su propio slice un estado global (el "cargando" de otro duck, por ejemplo) con `addCase`, en vez de leer el selector del SDK?
- [ ] ¿La action nueva es un aviso ("el usuario salió"), y no una orden para otro paquete ("borra las tarjetas")?
- [ ] ¿El efecto que tiene que correr en todo logout (token, Keychain) está en el host, y no en una mini app?
- [ ] ¿Algún archivo del SDK usa `@/` en vez de un import relativo?
- [ ] ¿Algún alias apunta a la carpeta de otro paquete?
- [ ] (Repos separados) ¿La mini app usa la versión exacta del SDK y de sus `peerDependencies`?

## Errores comunes y causa

| Síntoma | Causa probable |
|---|---|
| `could not find react-redux context value` | `react-redux` no es singleton, o la mini app creó su propio `<Provider>` |
| `Invalid hook call` | dos copias de `react` |
| El estado de la mini app desaparece al reabrir | slice inyectado con el mismo nombre por otra mini app |
| Funciona en dev, se rompe en producción | `requiredVersion` no definido (nadie avisa que la versión cambió) |
| Después del logout, el siguiente usuario ve datos del anterior | El slice de la mini app no maneja `loggedOut` |
| El botón Salir no hace nada después de reabrir la app | El logout vive en una mini app que no se cargó |
| El usuario cae en el login sin motivo cuando varias pantallas cargan juntas | Renovaciones en paralelo con refresh token rotativo |
| La mini app se queda "cargando" para siempre, o muestra la pantalla antes de tiempo, cuando se abre en medio de una carga | Copió un estado global con `addCase` y perdió un evento que pasó antes de inyectarse |
| Una mini app dejó de reaccionar a un evento después del deploy de otra | Quien dispara renombró o quitó el evento sin disparar el viejo junto por un tiempo |
| La app instalada se rompe tras el deploy de una mini app | la API del SDK cambió sin subir `runtimeVersion` |
| La pestaña de la mini app cae en el `ErrorBoundary` solo en el emulador Android, en dev | Faltó `adb reverse tcp:<puerto> tcp:<puerto>` para el puerto de la mini app |
