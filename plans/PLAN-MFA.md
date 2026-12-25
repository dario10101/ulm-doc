# ULM - Validacion de MFA para autenticacion

Ultima actualizacion: 2026-12-25 (**analisis cerrado, sin implementar**; veredicto en la seccion 4. C descartada en la fase 0 de PLAN-MCP: el step-up pasa a passkeys)
Evaluar si ULM necesita autenticacion multifactor y en que forma. Reemplaza la idea "MFA" de la wish-list.

---

## 1. Situacion actual

- Login solo con Google OIDC + PKCE; sesion en cookie httpOnly con token hasheado en `user_sessions` ([PLAN-AUTH.md](../technical/functionalities/PLAN-AUTH.md)).
- ULM **no tiene contraseñas**: el factor de autenticacion es la cuenta de Google. El MFA, si existe, lo aplica Google (verificacion en dos pasos del usuario).
- Proximas credenciales nuevas: tokens personales (PAT) y OAuth del MCP ([PLAN-MCP.md](./PLAN-MCP.md)); login con contraseña mencionado como futuro en [PLAN-BLOG.md](../technical/functionalities/PLAN-BLOG.md).

---

## 2. Modelo de amenazas: que resuelve MFA y que no

| Amenaza | ¿MFA en ULM ayuda? | Que si ayuda |
|---|---|---|
| Roban la contraseña de Google | No (es de Google) | Verificacion en dos pasos **en Google** (passkey o app) |
| Roban la cookie de sesion de ULM (malware, XSS) | No: la sesion ya esta autenticada | httpOnly (ya), CSP (T9), expiracion, lista de sesiones con "cerrar otras" |
| Se filtra un PAT del MCP | No: un token no pasa por MFA | Hash, expiracion, scopes, revocacion (ya en PLAN-MCP); **step-up al crearlo** |
| Alguien con tu PC desbloqueado crea un PAT o cambia permisos | **Si, en forma de step-up** | Re-autenticacion reciente para acciones sensibles |
| Futuro login con contraseña | **Si** | Segundo factor obligatorio para esa identidad |

Concepto: **step-up authentication** = pedir una autenticacion fresca (o mas fuerte) solo para acciones sensibles, en vez de MFA en cada login.

---

## 3. Opciones

| Opcion | Como | Costo | Valor hoy |
|---|---|---|---|
| A. Delegar en Google | Recomendar (o exigir por politica escrita) 2FA en Google para usuarios con permisos admin | 0 | Alto, ya funciona |
| B. Exigir que Google haya usado 2FA | Leer `amr`/`acr` del ID token | Bajo | **Verificar**: Google no garantiza esos claims para cuentas personales; probablemente inviable |
| **C. Step-up con Google** | Para acciones sensibles (crear PAT, aprobar cliente OAuth del MCP, cambiar permisos/usuarios, exportar datos): redirigir a Google con `max_age=0` o `prompt=login` y validar `auth_time` reciente en el ID token | Bajo: reusa el flujo OIDC existente | **Inviable** (verificado 2026-12-25): Google no soporta pedidos de re-autenticacion ni documenta `max_age`/`prompt=login`; `auth_time` exige app publicada y verificada (ULM esta en Testing). Ver PLAN-MCP seccion 9 |
| D. Passkeys (WebAuthn) | Segundo factor propio de ULM o login sin contraseña; libreria `webauthn` (py_webauthn) | Medio | **Elegida para el step-up** (2026-12-25): unica forma de pedir PIN/biometria antes de una accion sensible con login solo Google |
| E. TOTP (app autenticadora) | Secreto por usuario + codigos de respaldo | Medio | Solo con login por contraseña; inferior a passkeys (phishing) |
| F. Endurecer sesiones | Pantalla "sesiones activas" en Settings con revocar; revocar todas al quitar permisos | Bajo | Medio-alto, independiente de MFA |

---

## 4. Veredicto

- **No implementar MFA propio ahora.** Con login solo por Google, seria un segundo factor encima de otro proveedor que ya lo ofrece; agrega friccion sin cubrir las amenazas reales (cookie, token filtrado).
- **Si**: A (documentar/exigir 2FA en Google para admins) ya; **step-up con passkey (D) junto con la fase 1 de [PLAN-MCP.md](./PLAN-MCP.md)** (crear PAT exige passkey; reemplaza a C, inviable); F cuando se toque Settings.
- **Si algun dia hay login con contraseña**: segundo factor obligatorio, **passkeys (D)** antes que TOTP (E).
- B tiene la misma restriccion que `auth_time`: `amr` solo llega a apps publicadas y verificadas. Queda sin valor mientras ULM siga en modo Testing.

---

## 5. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | Step-up con passkey (D) para crear PAT (y aprobar clientes OAuth si se hace la fase 3 del MCP) | Hecha con PLAN-MCP fase 1 (falta prueba manual en navegador) |
| 2 | Sesiones activas + revocar (F) | Pendiente |
| 3 | Passkeys como segundo factor de login, solo si se agrega login con contraseña (la base sale de la fase 1) | Condicional |
