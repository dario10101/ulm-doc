# Pendientes tecnicos

Los ids `D*` vienen del plan de deuda original ([PLAN-DEUDA-TECNICA-2026-09.md](../plans/done/PLAN-DEUDA-TECNICA-2026-09.md)). Pendientes funcionales en [capabilities_wish-list.md](../functional/capabilities_wish-list.md).

| id | Prioridad | Pendiente |
|---|---|---|
| T2 | Alta | `ulm-repository/how-to/` sin commitear y el repo sin remoto. |
| T3 | Media | `/ai/ask` no registra en `ai_usage_events` (solo log). |
| T5 | Media | Vistas del calendario sin tests de componente; verificacion solo manual. |
| T6 | Baja | `POINTS_BY_IMPORTANCE` en `app/schemas/` siendo regla de negocio. |
| T7 | Baja | Router `dummy` montado en la app real. |
| T8 | Baja | `fn_user_subcategories.type` redundante (no se valida): decidir si se elimina. |
| T9 | Baja | Fase 4 del blog: CSP, rate limit, cache de Cloudflare con purga. Ver [PLAN-BLOG.md](./functionalities/PLAN-BLOG.md). |
| T10 | Baja | Renderizado hibrido: la parte publica (`/blog/<username>`, landing) con HTML completo desde el servidor (SSR o prerender) para SEO y previews de links; lo que esta detras del login sigue como SPA. Hoy todo es SPA y un crawler recibe un HTML vacio. Opciones a evaluar: prerender/SSR en el Worker de Cloudflare vs migrar a Nuxt con `routeRules` por ruta. |
| T11 | Media | `WeekService.create_week` no copia `detail` del template a la semana: el detalle escrito en Manage template no se ve en el checklist. |
