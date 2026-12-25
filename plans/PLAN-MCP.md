# ULM - Plan del servidor MCP

Ultima actualizacion: 2026-12-25 (**fases 0-2 hechas, sin commitear**; falta la prueba manual: passkeys en el navegador y el MCP con Claude Code/claude.ai tras el deploy. Fase 3 OAuth pospuesta, condicional)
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
| Deploy | Cloudflare Worker (proxy `/api/*`, [index.ts](../../ulm-web/worker/index.ts)) + Cloud Run + Neon | El endpoint MCP queda detras del mismo proxy y funciona con varias instancias. El `Host` que llega al backend es el de `*.run.app`, no `getulm.app`. |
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
| **A. Sub-app montada en `ulm-core`** (`/api/v1/mcp`), tools llaman a services | Sin red extra ni duplicar schemas; reusa DI, permisos, aislamiento por `user_id` y tests; un solo deploy | Acopla el ciclo de release del MCP al del core |
| B. Servicio aparte que llama a la API REST | Desacoplado; "via API" literal | Otro Cloud Run, otro deploy, auth en dos saltos, schemas duplicados; cada tool es un HTTP interno |

Recomiendo **A**. B solo tiene sentido si el MCP fuera publico para terceros o en otro lenguaje. Las tools usan la misma capa que la API (services), asi que el comportamiento es identico al de la web.

- SDK: `mcp` oficial de Python **2.x** (`MCPServer`, en `mcp.server.mcpserver`; en 2.x `FastMCP` fue renombrado y el import viejo falla), montado como app ASGI en FastAPI (`app.mount`), con su lifespan encadenado al de `main.py`.
- **Transporte Streamable HTTP en modo stateless** (`stateless_http=True`, `json_response=True`). Concepto: cada request MCP es autocontenido, sin sesion en memoria del servidor. Importa porque Cloud Run reparte requests entre instancias y escala a cero. Con la spec 2026-07-28 el protocolo mismo pasa a ser stateless (sin handshake `initialize`); la SDK atiende las dos variantes en el mismo endpoint.
- Ruta **`/api/v1/mcp`** (el prefijo de la API es `/api/v1`): el proxy del Worker ya la cubre. El discovery OAuth (solo fase 3) viviria en `/.well-known/...` en la raiz del dominio, que hoy el Worker no reenvia (`run_worker_first` en [wrangler.jsonc](../../ulm-web/wrangler.jsonc)).
- Proteccion contra DNS rebinding de la SDK (`TransportSecuritySettings`): `allowed_hosts` y `allowed_origins` salen de la config (incluye el host `*.run.app`); los valores por defecto solo aceptan localhost.

### 3.2 Autenticacion en dos etapas

1. **Token personal (PAT) - fase 1.** El usuario genera un token en Settings, lo pega en su cliente (`Authorization: Bearer ulm_pat_...`). Sirve para Claude Code (`--header`) y para **claude.ai web**: el dialogo "Add custom connector" acepta una cabecera fija (`static_headers`) en todos los planes. Es el mecanismo principal, no un paso intermedio.
   - Tabla `user_api_tokens`: `id`, `user_id`, `name`, `token_hash` (como `user_sessions`, nunca en claro), `prefix` visible, `scopes`, `created_at`, `last_used_at`, `expires_at`, `revoked_at`.
   - Se muestra una sola vez al crearlo. Revocable desde Settings.
   - Crearlo exige **step-up con passkey** de ULM (WebAuthn, [PLAN-MFA.md](./PLAN-MFA.md) opcion D): Google no permite forzar re-autenticacion (ver seccion 9).
   - El mismo PAT sirve para clientes REST propios (sync de notas, [PLAN-NOTES.md](./PLAN-NOTES.md)), no solo para MCP.
   - Nueva dependencia `get_current_user_from_token`; el resto (permisos, `user_id`) igual que con la cookie.
2. **OAuth 2.1 - fase 3, pospuesta (condicional).** Solo si un cliente no acepta la cabecera fija (p. ej. el movil, sin confirmar) o si se quiere evitar copiar secretos. ULM actua como servidor de autorizacion: authorization code + PKCE, y en el paso de login reusa el Google OIDC existente. Requiere publicar *Protected Resource Metadata* (RFC 9728) y *Authorization Server Metadata* (RFC 8414), y registro de clientes (dinamico RFC 7591 o metadata por URL, ver 8). Los tokens emitidos van a la misma tabla con `scopes` y expiracion corta + refresh.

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
| `get_recent_weights` | read | `weight` | `WeightService` | 2 |
| `list_today_tasks` | read | `planning` | `ChecklistTaskService` | 2 |
| `set_task_status` (COMPLETE/FAILED/PENDING) | write | `planning` | `ChecklistTaskService` | 2 |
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
| 0 | Spike: verificar SDK, montaje en FastAPI, stateless en Cloud Run, como configura cada cliente | Hecha (seccion 9) |
| 1 | Upgrade pydantic/uvicorn + passkeys (step-up) + tokens personales: tablas + migracion, endpoints, UI en Settings -> Security | Hecha (falta prueba manual en navegador) |
| 2 | Servidor MCP en `/api/v1/mcp` + tools minimas (seccion 4) + filtro por permisos/scopes + tests; probado con Claude Code y claude.ai web | Hecha (falta prueba manual con Claude) |
| 3 | OAuth 2.1 (solo si un cliente no acepta cabecera fija) | Pospuesta |
| 4 | Auditoria, rate limit, mas tools diarias | Pendiente |
| 5 | Cierre financiero: tools de inversiones, creditos y patrimonio + prompt | Pendiente (depende de los planes de cada dominio) |
| 6 | Conocimiento: tools de notas, repaso y sesiones + prompt | Pendiente (depende de [PLAN-NOTES.md](./PLAN-NOTES.md) fase 3) |

### Fase 1 - Passkeys y tokens personales

- **Dependencias** (commit propio, antes de todo): `pydantic>=2.12` (hoy 2.9.2) y `uvicorn>=0.31.1` (hoy 0.31.0), exigidos por `mcp`; se agregan `mcp==2.4.1` y `webauthn==3.1.0`. FastAPI 0.115.0 y Starlette 0.38.6 no cambian. Probado en la fase 0: los 647 tests pasan.
- **Passkeys** (`user_passkeys`: `user_id`, `credential_id`, `public_key`, `sign_count`, `name`, `created_at`, `last_used_at`), con `webauthn` (py_webauthn):
  - Registro desde Settings con la sesion normal (`/me/passkeys`); la primera passkey no exige step-up, las siguientes si. Listar y borrar (borrar tambien exige step-up).
  - Step-up: `POST /me/step-up/options` -> el navegador firma con `navigator.credentials.get` (`userVerification: required`: PIN/biometria) -> `POST /me/step-up`. Marca la sesion (`user_sessions.step_up_at`) por 5 minutos: es de la sesion, no del usuario.
  - Concepto: el *challenge* es un valor aleatorio de un solo uso que el autenticador firma; impide reusar una firma vieja. **Se guarda en la sesion** (`user_sessions.webauthn_challenge`, con proposito `register`/`step_up` y vencimiento) y se borra al usarlo con exito. Se descarto la cookie firmada: una cookie no se puede invalidar, asi que la firma se podria reenviar hasta que venza.
  - `rp_id` = dominio del front (`getulm.app`; `localhost` en local), de config.
  - Sin passkey registrada no se puede crear un PAT: la UI lleva a registrarla.
- Back de tokens: `user_api_tokens` + repository/service siguiendo el patron de `weights`. Endpoints bajo `/me/tokens` (listar, crear, `POST /me/tokens/{id}/revoke`; permiso: solo sesion, como `/me`; crear exige cookie con step-up vigente, no otro token: 403 `step_up_required` si falta). Revocar no pide step-up.
- Maximo 5 tokens activos por usuario; vencimiento obligatorio de 7, 30 o 90 dias. Acceso `read` o `write` (write incluye read).
- **La API REST no acepta PAT** (decidido en la implementacion): solo el MCP los valida, con `ApiTokenService.resolve`. Habilitarlos en REST abriria toda la API, borrados incluidos, a una credencial guardada en un cliente de terceros. Si PLAN-NOTES necesita sync por REST, se agrega con un scope propio y solo en sus rutas.
- Front: Settings -> Security (passkeys y tokens): nombre, acceso, vencimiento; el token se muestra una vez con boton copiar. `withStepUp` (`services/securityApi.ts`) reintenta la accion despues de confirmar con la passkey cuando el backend responde `step_up_required`.
- Codigo: [passkey_service.py](../../ulm-core/app/services/passkey_service.py), [api_token_service.py](../../ulm-core/app/services/api_token_service.py), [passkeys.py](../../ulm-core/app/integrations/passkeys.py), [me_security.py](../../ulm-core/app/api/routes/me_security.py), [SecurityPanel.vue](../../ulm-web/src/components/account/SecurityPanel.vue). Tests: `test_me_security.py` (36), `security.spec.ts` (7).
- Bloqueo por perder la unica passkey: `python -m scripts.manage_users reset-passkeys <email>` (consola, sin step-up) borra todas las del usuario.
- Tests: hash en base, revocado/expirado -> 401, aislamiento entre usuarios, `last_used_at`, crear sin step-up -> 403, step-up vencido, challenge reusado. La verificacion WebAuthn se reemplaza en tests detras de un `Protocol` (como `GoogleOAuthClient`).

### Fase 2 - Servidor MCP

- `app/mcp/` (server, registro de tools, adaptador token -> usuario -> services). Las tools reciben los services por la misma DI; nada de SQL directo.
- Patron validado en el spike: subclase de `MCPServer` que sobreescribe `list_tools` y `call_tool` para filtrar por permiso y scope del token (`get_access_token()`); `TokenVerifier` propio que busca el PAT en base; la tool no permitida responde `ToolError` ("Unknown tool"), igual que una inexistente. Tools sincronas: la SDK las corre en un hilo, asi que llaman a los services sync sin bloquear el event loop. `verify_token` es async: la consulta a base va con `anyio.to_thread`.
- Sesion de base por llamada a tool (no una por request HTTP larga).
- Tests: cliente MCP en memoria del SDK contra el server; `tools/list` filtrado por permiso y scope; cada tool con usuario sin permiso -> no aparece / error.
- Prueba manual con MCP Inspector, con Claude Code (`claude mcp add --transport http ulm https://getulm.app/api/v1/mcp --header "Authorization: Bearer ..."`) y con claude.ai web (custom connector, "Request headers": `Authorization: Bearer ...`; el valor se manda tal cual, con el `Bearer `). La prueba con claude.ai la hace el usuario: Claude conecta desde la infraestructura de Anthropic, necesita la URL publica.
- **Implementado**: [server.py](../../ulm-core/app/mcp/server.py) (verificador PAT, `TOOL_RULES` permiso+scope, filtro en vivo, decorador `ulm_tool` que traduce `DomainError`/validacion a `ToolError`), [context.py](../../ulm-core/app/mcp/context.py) (mini resolvedor de `Depends` que reusa `deps.py` y respeta `dependency_overrides` de los tests; una sesion de base por tool), [tools.py](../../ulm-core/app/mcp/tools.py) (7 tools; nombres de categoria/metodo de pago se resuelven sin tildes ni mayusculas; ambiguo o desconocido -> `ToolError` con las opciones validas). Streamable HTTP *stateless* con respuesta JSON; sirve el protocolo 2026-07-28 y el 2025-11-25 con handshake.
- `/api/v1/mcp` y `/api/v1/mcp/` son dos rutas exactas (no un mount): el mount respondia 307 a una URL absoluta que detras del Worker apuntaria a Cloud Run. `McpAsgiApp` recrea la app de la SDK en cada lifespan (el session manager solo corre una vez por instancia; rompia los tests).
- Proteccion DNS rebinding: `MCP_ALLOWED_HOSTS` (config; prod en `ulm-infra/prod/core.env.yaml`, se aplica con `gcloud run deploy --env-vars-file`). Origin ajeno -> 403.
- Tests: `test_mcp.py` (27). Smoke test con el cliente real de la SDK contra uvicorn local: OK (token `read` no ve las tools de escritura).

### Fase 3 - OAuth (pospuesta, condicional)

Requisitos de Claude verificados en la fase 0 (seccion 9): 401 con `WWW-Authenticate: Bearer resource_metadata="<url absoluta>"`; `resource` de la metadata igual a la URL del MCP; S256 obligatorio; Claude manda `resource` (RFC 8707); redirect `https://claude.ai/api/mcp/auth_callback` (Claude Code: loopback, puerto ignorado); refresh con rotacion. Cliente recomendado: **CIMD** (`client_id_metadata_document_supported: true` + `none` en `token_endpoint_auth_methods_supported`), DCR como alternativa. La SDK trae DCR del lado servidor, no CIMD.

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
| Spec MCP vigente | **Resuelto** (seccion 9). |
| Clientes | **Resuelto**: claude.ai web acepta cabecera fija; Claude Code con `--header`. Abierto: si un conector agregado en la web se usa desde el movil y Desktop (no documentado; probar en fase 2). |
| SDK | **Resuelto** (seccion 9). |
| Worker | `/api/*` ya pasa; `/.well-known/*` solo importa si se hace la fase 3. |
| Alcance de fase 1 | **Decidido 2026-12-25**: el PAT es el mecanismo principal; fase 3 pospuesta. |
| Nombre de las tools | **Decidido**: prefijo `ulm_` (seccion 3.4). |
| Tamaño de lote | Limite de registros por llamada `dry_run=false` (p. ej. 50) y si un error invalida el lote entero (recomendado: si, transaccion unica). |

---

## 9. Resultado de la fase 0 (2026-12-25)

Spike en un venv aparte, fuera del repo (FastAPI 0.115 + `mcp` 2.4.1 + TestClient). Nada quedo en el codigo.

| Tema | Resultado |
|---|---|
| Dependencias | `mcp` (1.x y 2.x) exige `pydantic>=2.11/2.12` y `uvicorn>=0.31.1`. Con pydantic 2.14.4 y uvicorn 0.58 la suite del core pasa entera (647 tests). FastAPI y Starlette no cambian. `mcp` 2.x trae `httpx2` (paquete aparte, convive con el `httpx` 0.27 del core). |
| SDK 2.x | `FastMCP` -> `MCPServer`. Auth: `token_verifier` (resource server) o `auth_server_provider` (AS dentro del server; la SDK recomienda el primero). |
| Montaje | `app.mount("/api/v1/mcp", mcp.streamable_http_app(streamable_http_path="/", stateless_http=True, json_response=True))` + lifespan encadenado. Funciona. |
| Protocolo | Spec vigente **2026-07-28** (stateless, sin `initialize`; cabeceras `Mcp-Method`/`Mcp-Name` y `_meta` por request). La SDK atiende tambien 2025-11-25 con handshake en el mismo endpoint: probado con los dos. |
| Auth | Sin token o token invalido -> 401 con `WWW-Authenticate`. `tools/list` filtrado por permiso/scope y `tools/call` rechazado con `ToolError`: probado. `Origin` ajeno -> 403. |
| claude.ai | Acepta cabecera fija (API key o hasta 4 request headers) en todos los planes. Conecta desde la nube de Anthropic: URL publica, IPv4, puerto 443. Para OAuth: CIMD recomendado, DCR soportado, client id manual posible. |
| Step-up con Google | **Inviable**. Google: "does not support Google Account reauth requests"; no documenta `max_age` ni `prompt=login`. `auth_time` llega solo pidiendolo en `claims` y con la app publicada, verificada y "Session age claims" activado; ULM esta en modo Testing. Se usa passkey (ver fase 1 y [PLAN-MFA.md](./PLAN-MFA.md)). |
| Passkeys | `webauthn` 3.1.0 instala sin conflictos. |

Fuentes: [claude.com/docs/connectors/building/authentication](https://claude.com/docs/connectors/building/authentication), [claude.com/docs/connectors/custom/remote-mcp](https://claude.com/docs/connectors/custom/remote-mcp), [claude.com/blog/bringing-mcp-2026-07-28-to-claude](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude), [developers.google.com/identity/siwg/security-bundle](https://developers.google.com/identity/siwg/security-bundle), [developers.google.com/identity/openid-connect/openid-connect](https://developers.google.com/identity/openid-connect/openid-connect).
