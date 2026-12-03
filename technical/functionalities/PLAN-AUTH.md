# ULM - Auth y multiusuario

Estado: terminado. App abierta a 5-10 usuarios invitados con datos aislados. Deploy en [PLAN-DEPLOY.md](./PLAN-DEPLOY.md).

## Resumen

- Login solo con Google, acceso por invitacion, admin por config, permisos por dominio, gestion de usuarios en Settings -> System -> Users y onboarding automatico.

## Como esta implementado

- **Aislamiento**: todos los repositories filtran por `user_id` de la sesion.
- **Login**: Google OIDC + PKCE con `joserfc`/`httpx`/`itsdangerous` (no authlib: su integracion httpx esta deprecada). Identidades en `user_identities` (una contraseña futura = otra fila); sesion en cookie httpOnly con el token hasheado en `user_sessions`. Google Cloud en modo Testing con lista de test users.
- **Registro**: `REGISTRATION_MODE=invite_only` (`open` ya soportado). Zona horaria tomada del navegador en el primer login. Alta manual tambien con `scripts/manage_users.py`.
- **Admin**: `ADMIN_EMAILS` en config, no fila en base: todos los permisos, entra sin invitacion, no editable.
- **Permisos** por dominio base (`weight`, `meals`, `finances`, `planning` = checklist + calendario) y avanzado `<dominio>.ai`; luego se sumaron `blog`, `english`, `ai`. Routers en `PRIVATE_ROUTERS`/`PUBLIC_ROUTERS`; los tests fallan si una ruta queda sin sesion o sin permiso.
- **Front**: `useAuth`, guard de rutas, manejo global de 401, logout, Settings con `/me`; `/admin/users`.
- **Onboarding**: al registrarse se copian las plantillas `fn_default_*` en `UserAdminService.register`, en la misma transaccion que el alta. Los demas dominios no necesitan semilla (English y blog crean su registro al primer uso). Se descarto preguntar por dominio.

## Siguientes pasos

Ninguno planeado. Fuera de alcance: borrar invitaciones o editar email desde la UI, log de auditoria, login con contraseña (diseño previsto en [PLAN-BLOG.md](./PLAN-BLOG.md)).
