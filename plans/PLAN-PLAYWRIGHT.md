# ULM - Plan de Playwright conectado al navegador

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; verificar comandos y flags al ejecutar la fase 1: el paquete cambia seguido)
Que Claude Code pueda manejar un navegador para hacer las **pruebas manuales en navegador** que estan pendientes (blog, links, English, dashboard en [capabilities_in-progress.md](../functional/capabilities_in-progress.md)), sacar capturas y depurar UI. Despues, opcionalmente, tests e2e en CI.

---

## 1. Dos objetivos distintos

| Objetivo | Herramienta | Quien lo usa |
|---|---|---|
| **A. Agente que navega** (exploratorio, verificar un cambio, reproducir un bug) | Servidor MCP de Playwright (`@playwright/mcp`) registrado en Claude Code | Claude, a pedido |
| B. Tests e2e de regresion | `@playwright/test` en `ulm-web` + CI | CI |

Este plan prioriza A. B solo cuando haya flujos estables que valga la pena proteger.

---

## 2. Como conectar el navegador: opciones

| Opcion | Como | Sesion de Google | Riesgo |
|---|---|---|---|
| **1. Perfil dedicado persistente** (recomendada) | `@playwright/mcp` con `--user-data-dir` propio. Inicias sesion una vez a mano en ese perfil; queda guardada | Se reusa la cookie de ULM; el login de Google lo haces tu | Bajo: el agente solo ve ese perfil |
| 2. Extension en tu Chrome real | `@playwright/mcp --extension` + extension "Playwright MCP Bridge"; el agente usa pestañas de tu navegador | Tu sesion real | **Alto**: el agente tiene acceso a todo lo logueado (correo, bancos). Evitar |
| 3. CDP | Chrome lanzado con `--remote-debugging-port=9222 --user-data-dir=<dir>` y `@playwright/mcp --cdp-endpoint http://localhost:9222` | Lo que tenga ese perfil | Medio; Chrome reciente **no** permite depuracion remota sobre el perfil por defecto, asi que termina siendo la opcion 1 con mas pasos |
| 4. Claude in Chrome | Extension de Anthropic (ya disponible en tu entorno) | Tu Chrome | Como la 2; util para tareas puntuales, no para pruebas repetibles |

Concepto: **CDP** (*Chrome DevTools Protocol*) es el protocolo con el que Playwright controla Chromium; "conectarse al navegador" = hablar CDP con un Chrome ya abierto en vez de lanzar uno nuevo.

Nota: Google a veces bloquea el login en navegadores automatizados ("este navegador no es seguro"). Por eso el login se hace **a mano** en el perfil dedicado (lanzado por el MCP con `--headed`); si aun asi lo bloquea, opcion 3 con un Chrome lanzado normalmente sobre ese mismo `--user-data-dir`.

---

## 3. Fase 1 - Configuracion (opcion 1)

1. Verificar Node (`node -v`) y la version vigente de `@playwright/mcp`.
2. Registrar el servidor en Claude Code, alcance `local` (la raiz del workspace no es un repo git; no hay `.mcp.json` compartido):
   ```
   claude mcp add playwright -s local -- cmd /c npx -y @playwright/mcp@latest --browser chrome --user-data-dir C:\Users\AsusTUF\.ulm-playwright-profile --allowed-origins "http://localhost:5173;https://getulm.app;https://accounts.google.com"
   ```
   (`cmd /c` porque en Windows `npx` es un `.cmd`. `--allowed-origins` limita a donde puede navegar el agente; verificar el separador de la lista en la doc vigente.)
3. Primera vez: pedir a Claude abrir `http://localhost:5173`, iniciar sesion a mano con Google en esa ventana. Cerrar y volver a abrir para confirmar que la sesion persiste.
4. Permisos de Claude Code: permitir las tools de lectura (`browser_snapshot`, `browser_take_screenshot`, `browser_navigate`) en `settings.local.json`; dejar con confirmacion las que escriben (clicks en prod).
5. Guia corta en `ulm-repository/how-to/playwright-mcp.md` con los comandos que funcionaron.

Reglas de uso:
- **Contra `localhost` por defecto.** Contra `getulm.app` (datos reales) solo lectura salvo pedido explicito.
- Nunca guardar el perfil dentro de un repo (tiene cookies).

---

## 4. Fase 2 - Pruebas manuales asistidas

Checklist por funcionalidad pendiente (blog, links, English sin microfono, dashboard): Claude recorre el flujo con `browser_snapshot` (arbol de accesibilidad, mas barato y robusto que capturas), reporta fallos con captura. El microfono de English sigue siendo manual.

---

## 5. Fase 3 - e2e en CI (opcional)

- `@playwright/test` en `ulm-web`, contra el back levantado en CI con Postgres.
- Auth: **no** automatizar Google. Endpoint de login de prueba que crea una sesion para un usuario seed, habilitado **solo** con una variable de entorno de test y con un test que falla si esta activo con config de prod. Concepto: *test seam*; el riesgo es dejarlo prendido en prod, por eso el test guardian.
- Pocos flujos criticos (login de prueba -> add expense -> ver en lista; blog publico).

---

## 6. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | MCP de Playwright con perfil dedicado + guia how-to | Pendiente |
| 2 | Pruebas manuales asistidas de lo pendiente en navegador | Pendiente |
| 3 | e2e en CI con login de prueba | Pendiente (opcional) |
