# ULM - Plan del servidor MCP

Ultima actualizacion: 2026-12-02 (**v2 del plan, sin empezar**: alineado con los planes de inversiones, creditos, patrimonio, notas, estudio, MFA y creditos de IA; decisiones abiertas en la seccion 8)
Exponer ULM como servidor MCP para que un cliente de IA (Claude Code, Claude Desktop, claude.ai web/movil) lea y registre datos del usuario con lenguaje natural: "anota 45.000 de supermercado con debito", "peso 78,2 hoy", "que tengo hoy?".

---

## 1. Punto de partida (verificado en el codigo)

| Pieza | Donde | Implicancia para el MCP |
|---|---|---|
| Auth | [deps.py](../../ulm-core/app/api/deps.py) `get_current_user` | Solo cookie de sesion (Google OIDC). Un cliente MCP no tiene cookie: **hace falta un mecanismo de token nuevo**. |
| CSRF | [csrf.py](../../ulm-core/app/core/csrf.py) | Sin `Origin` no aplica: un cliente MCP (no navegador) pasa sin cambios. |
| Permisos | [permissions.py](../../ulm-core/app/services/permissions.py), `PRIVATE_ROUTERS` en [main.py](../../ulm-core/app/main.py) | Por dominio. Las tools deben respetar los mismos permisos, sin catalogo paralelo. |
| Logica | `app/services/*` | Las rutas ya delegan en services; las tools pueden llamar a los mismos services (mismo patron que la "fase 2 = agente" del modulo IA). |
| Zona horaria | `users.timezone`, `cld_task_sync.py` | Las tools hablan hora de pared del usuario, igual que la API. |
| Deploy | Cloudflare Worker (proxy `/api`) + Cloud Run + Neon | El endpoint MCP debe quedar detras del mismo proxy y funcionar con varias instancias. |
| Antecedente | [wish-list](../functional/capabilities_wish-list.md) "MCP server para registrar desde Claude" | Este plan lo reemplaza. |

---

## 2. Vision y alcance

- **Objetivo v1**: registrar y consultar lo cotidiano desde Claude sin abrir la web. Prioridad: gastos, peso, tareas del dia.
- **Genericidad Alta**: cualquier usuario invitado conecta su propio cliente y ve solo sus datos y sus dominios con permiso.
- **No es** un segundo backend ni una API nueva: es otra *capa de entrada* (como las rutas HTTP) sobre los mismos services.
- **Fuera de alcance v1**: borrados, administracion (`/system/*`, `/admin/*`), blog, English (flujos con audio/UI), edicion masiva.
- **Usos previstos despues de v1** (cada plan define sus tools; este plan define el marco comun):

| Plan | Uso del MCP | Fase aqui |
|---|---|---|
| [PLAN-INVESTMENTS.md](./PLAN-INVESTMENTS.md) | Claude lee extractos (Tyba, Nu, Lulo...) y registra periodos con `dry_run` | 5 |
| [PLAN-CREDITS.md](./PLAN-CREDITS.md) | Igual, con pagos de credito | 5 |
| [PLAN-NET-WORTH.md](./PLAN-NET-WORTH.md) | Saldos manuales y consulta del patrimonio; prompt "cierre financiero" | 5 |
| [PLAN-NOTES.md](./PLAN-NOTES.md) / [PLAN-STUDY.md](./PLAN-STUDY.md) | Buscar/leer notas, tarjetas vencidas, registrar repasos (repaso por voz desde el movil) | 6 |
| [PLAN-NOTES.md](./PLAN-NOTES.md) | Sync git -> ULM usa el **PAT por REST**, no MCP | 1 |
| [PLAN-MFA.md](./PLAN-MFA.md) | Crear PAT y aprobar clientes OAuth exige login reciente (step-up) | 1 y 3 |
| [PLAN-AI-CREDITS.md](./PLAN-AI-CREDITS.md) | Las tools no gastan IA de ULM; si una lo hiciera, pasa por el guard de presupuesto | - |

---

## 3. Decisiones de arquitectura (propuestas)

### 3.1 Donde vive: dentro de `ulm-core` (recomendado)

| Opcion | Pro | Contra |
|---|---|---|
| **A. Sub-app montada en `ulm-core`** (`/api/mcp`), tools llaman a services | Sin red extra ni duplicar schemas; reusa DI, permisos, aislamiento por `user_id` y tests; un solo deploy | Acopla el ciclo de release del MCP al del core |
| B. Servicio aparte que llama a la API REST | Desacoplado; "via API" literal | Otro Cloud Run, otro deploy, auth en dos saltos, schemas duplicados; cada tool es un HTTP interno |

Recomiendo **A**. B solo tiene sentido si el MCP fuera publico para terceros o en otro lenguaje. Las tools usan la misma capa que la API (services), asi que el comportamiento es identico al de la web.

- SDK: `mcp` oficial de Python (`FastMCP`), montado como app ASGI en FastAPI.
- **Transporte Streamable HTTP en modo stateless** (`stateless_http=True`). Concepto: cada request MCP es autocontenido, sin sesion en memoria del servidor. Importa porque Cloud Run reparte requests entre instancias y escala a cero; SSE con estado se romperia.
- Ruta bajo `/api/mcp` para que el proxy del Worker ya la cubra. Ojo: el discovery OAuth (fase 3) vive en `/.well-known/...` en la raiz del dominio: el Worker tiene que proxiarlo tambien.

### 3.2 Autenticacion en dos etapas

1. **Token personal (PAT) - fase 1.** El usuario genera un token en Settings, lo pega en su cliente (`Authorization: Bearer ulm_pat_...`). Sirve para Claude Code y Claude Desktop (configuracion por headers). Minimo para validar el valor real antes de invertir en OAuth.
   - Tabla `user_api_tokens`: `id`, `user_id`, `name`, `token_hash` (como `user_sessions`, nunca en claro), `prefix` visible, `scopes`, `created_at`, `last_used_at`, `expires_at`, `revoked_at`.
   - Se muestra una sola vez al crearlo. Revocable desde Settings.
   - Crearlo exige autenticacion reciente con Google (*step-up*, [PLAN-MFA.md](./PLAN-MFA.md) opcion C).
   - El mismo PAT sirve para clientes REST propios (sync de notas, [PLAN-NOTES.md](./PLAN-NOTES.md)), no solo para MCP.
   - Nueva dependencia `get_current_user_from_token`; el resto (permisos, `user_id`) igual que con la cookie.
2. **OAuth 2.1 - fase 3.** Necesario para **claude.ai web/movil** (los conectores custom no aceptan un header fijo). ULM actua como servidor de autorizacion: authorization code + PKCE, y en el paso de login reusa el Google OIDC existente. Requiere publicar *Protected Resource Metadata* (RFC 9728) y *Authorization Server Metadata* (RFC 8414), y registro de clientes (dinamico RFC 7591 o metadata por URL, ver 8). Los tokens emitidos van a la misma tabla con `scopes` y expiracion corta + refresh.

Concepto: el servidor MCP es un *resource server* (valida tokens) y ULM pasa a ser tambien *authorization server* (los emite). Es la parte cara del plan; por eso va despues de probar el valor con PAT.

### 3.3 Permisos y scopes

- Una tool pertenece a un dominio y exige el mismo `Permission` que su router. **`tools/list` devuelve solo las tools que el usuario puede usar**: el modelo no ve lo que no puede ejecutar.
- Scopes del token: `read` y `write`. Un token `read` no ve tools de escritura. Permiso efectivo = permisos del usuario ∩ scopes del token.
- Test equivalente a `test_permissions.py`: falla si una tool no declara permiso.

### 3.4 Reglas para las tools

- **Sin borrados en v1.** Un LLM se equivoca; un registro erroneo se corrige en la web. Si luego se agregan, con id explicito (nunca "el ultimo").
- **Entradas por nombre, no por id** donde el modelo no conoce ids (categoria, metodo de pago): la tool resuelve el nombre contra el catalogo del usuario y, si es ambiguo o no existe, devuelve error con las opciones validas en vez de adivinar.
- Fechas opcionales: por defecto "hoy" en la zona del usuario. Hora de pared, sin offset, igual que la API.
- Toda escritura devuelve el registro creado (id + campos normalizados) para que el modelo confirme al usuario lo que quedo guardado.
- Descripciones de tools en ingles (codigo en ingles), cortas y con ejemplos de valores.
- Errores de dominio (`services/errors.py`) se traducen a errores de tool legibles, no a 500.
- **Prefijo `ulm_`** en todos los nombres (`ulm_add_expense`): evita choques con otros MCP conectados al mismo cliente.
- **Escrituras por lote con `dry_run`** (extractos, cierre financiero): la tool acepta varios registros y `dry_run` (por defecto `true`). En `dry_run` valida, calcula y devuelve la vista previa (resultados, alertas, duplicados) sin guardar; el modelo la muestra y solo con confirmacion del usuario repite la llamada con `dry_run=false`. Stateless: no hay "preview token" en el servidor, se reenvian los datos. Idempotente por las claves unicas de cada plan.
- **Crear entidades es explicito**: una tool de carga nunca crea un producto/credito/categoria implicitamente; si no existe, devuelve las opciones y hay una tool aparte para crearlo.
- La IA extrae, **el service calcula** (rendimientos, saldos, FSRS): las tools reciben datos crudos, no resultados.

---

## 4. Tools candidatas

| Tool | Tipo | Permiso | Service | Fase |
|---|---|---|---|---|
| `get_today` | read | sesion (filtra por permiso) | `DashboardService` | 2 |
| `get_week_pulse` | read | sesion | `DashboardService` | 4 |
| `list_expense_options` | read | `finances` | `ExpenseService` (options) | 2 |
| `add_expense` | write | `finances` | `ExpenseService` | 2 |
| `list_expenses` / `get_expense_summary` | read | `finances` | `ExpenseService` | 4 |
| `add_income` (directo) | write | `finances` | `IncomeService` | 4 |
| `add_weight` | write | `weight` | `WeightService` | 2 |
| `get_weight_summary` | read | `weight` | `WeightService` | 2 |
| `list_today_tasks` | read | `planning` | `ChecklistTaskService` | 2 |
| `set_task_done` | write | `planning` | `ChecklistTaskService` | 2 |
| `add_checklist_task` | write | `planning` | `ChecklistTaskService` | 4 |
| `add_calendar_task` / `add_calendar_event` | write | `planning` | `CldTaskService`, `CldUserEventService` | 4 |
| `add_meal` | write | `meals` | `MealService` | 4 |
| `list_investment_products` / `create_investment_product` | read / write | `finances` | `InvestmentService` | 5 |
| `record_investment_periods` (lote, `dry_run`) | write | `finances` | `InvestmentService` | 5 |
| `list_credits` / `record_credit_payments` (lote, `dry_run`) | read / write | `finances` | `CreditService` | 5 |
| `set_account_balances` (lote, `dry_run`) / `get_net_worth` | write / read | `finances` | `NetWorthService` | 5 |
| `search_notes` / `get_note` | read | `notes` | `NoteService` | 6 |
| `get_due_cards` / `record_card_review` | read / write | `notes` | `ReviewService` | 6 |
| `log_study_session` | write | `notes` | `StudySessionService` | 6 |

Fase 2 = el set minimo para el uso diario. El resto se suma segun lo que se use de verdad. Todas llevan el prefijo `ulm_` (omitido en la tabla). Las de fase 5-6 existen solo cuando su plan tenga el service.

*Prompts* MCP (plantillas que el usuario elige en el cliente): "cierre financiero de <mes>" (fase 5) y "sesion de repaso" (fase 6) ya tienen un flujo concreto que guiar; "resumen de mi semana" opcional en fase 4. *Resources* de solo lectura (catalogos) solo si aportan sobre las tools.

---

## 5. Fases

| # | Fase | Estado |
|---|---|---|
| 0 | Spike: verificar SDK, montaje en FastAPI, stateless en Cloud Run, como configura cada cliente (seccion 8) | Pendiente |
| 1 | Tokens personales: tabla + migracion, dependencia bearer, endpoints crear/listar/revocar, UI en Settings | Pendiente |
| 2 | Servidor MCP en `/api/mcp` + tools minimas (seccion 4) + filtro por permisos/scopes + tests; probado con Claude Code y Desktop | Pendiente |
| 3 | OAuth 2.1 para conectar desde claude.ai (web/movil) | Pendiente |
| 4 | Auditoria, rate limit, mas tools diarias | Pendiente |
| 5 | Cierre financiero: tools de inversiones, creditos y patrimonio + prompt | Pendiente (depende de los planes de cada dominio) |
| 6 | Conocimiento: tools de notas, repaso y sesiones + prompt | Pendiente (depende de [PLAN-NOTES.md](./PLAN-NOTES.md) fase 3) |

### Fase 1 - Tokens personales

- Back: `user_api_tokens` + repository/service siguiendo el patron de `weights`. Endpoints bajo `/me/tokens` (permiso: solo sesion, como `/me`; crear token exige cookie, no otro token).
- Limite de tokens activos por usuario (p. ej. 5) y expiracion obligatoria (p. ej. 90 dias).
- Front: seccion "API tokens" en Settings: nombre, scopes, fecha de expiracion; el token se muestra una vez con boton copiar.
- Tests: hash en base, revocado/expirado -> 401, aislamiento entre usuarios, `last_used_at`.

### Fase 2 - Servidor MCP

- `app/mcp/` (server, registro de tools, adaptador token -> usuario -> services). Las tools reciben los services por la misma DI; nada de SQL directo.
- Sesion de base por llamada a tool (no una por request HTTP larga).
- Tests: cliente MCP en memoria del SDK contra el server; `tools/list` filtrado por permiso y scope; cada tool con usuario sin permiso -> no aparece / error.
- Prueba manual con MCP Inspector y con Claude Code (`claude mcp add --transport http ulm https://getulm.app/api/mcp --header "Authorization: Bearer ..."`).

### Fase 3 - OAuth

- Endpoints: metadata (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`), `/authorize` (pantalla de consentimiento en la web: cliente, scopes), `/token`, registro de clientes.
- Login dentro de `/authorize` = el flujo Google ya existente; consentimiento explicito del usuario.
- Respuesta 401 del MCP con `WWW-Authenticate` apuntando a la metadata.
- Tests del flujo completo y de PKCE.

### Fase 4 - Endurecimiento y ampliacion

Va **antes** de las fases 5-6: escrituras financieras por lote necesitan auditoria.

- Tools restantes de la seccion 4 segun uso.
- Auditoria: tabla o log estructurado de llamadas (usuario, token, tool, resultado), visible al usuario ("que hizo Claude en mi cuenta").
- Rate limit por token.

---

## 6. Seguridad

- Un token con `write` es equivalente a la sesion del usuario en esos dominios: hash en base, expiracion, revocacion, nunca en logs.
- **Prompt injection**: si una tool devuelve texto escrito por el usuario (notas, descripciones), un contenido malicioso podria instruir al modelo. Mitigacion v1: sin borrados y escrituras acotadas; el cliente (Claude) pide confirmacion de tools de escritura.
- Las tools no exponen administracion ni datos de otros usuarios (mismo `user_id` obligatorio en repositories, ya cubierto por `test_ownership.py`).
- Validar `Origin` en el endpoint MCP si viene (recomendacion de la spec contra DNS rebinding); hoy `OriginCheckMiddleware` ya lo hace en escrituras.

---

## 7. Costo

Sin costo de LLM para ULM: el modelo lo paga el cliente (la suscripcion de Claude del usuario). Por eso es el canal recomendado para leer extractos (inversiones, creditos): el PDF no pasa por la API de IA de ULM. No toca F2 (tope de tokens): las tools no llaman a OpenAI. Si una tool futura usara IA de ULM (p. ej. `interpret_pulse`), pasaria por el guard de presupuesto de [PLAN-AI-CREDITS.md](./PLAN-AI-CREDITS.md).

---

## 8. Abiertas / verificar en fase 0

| Tema | Pregunta |
|---|---|
| Spec MCP vigente | Version de la spec de auth al implementar; registro dinamico (RFC 7591) vs *Client ID Metadata Documents*: que exige hoy claude.ai. |
| Clientes | Si Claude Desktop acepta header bearer en conectores remotos o solo OAuth; si claude.ai permite client id/secret manual (atajo para fase 3). |
| SDK | Montaje de `FastMCP` stateless dentro de FastAPI (lifespan, middlewares) y compatibilidad con la version de FastAPI/Starlette del core. |
| Worker | Proxy de `/.well-known/*` y que no corte requests largos/streaming. |
| Alcance de fase 1 | Si basta con PAT para el uso real (Claude Code/Desktop) y la fase 3 puede esperar. |
| Nombre de las tools | **Decidido**: prefijo `ulm_` (seccion 3.4). |
| Tamaño de lote | Limite de registros por llamada `dry_run=false` (p. ej. 50) y si un error invalida el lote entero (recomendado: si, transaccion unica). |
