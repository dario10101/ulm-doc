# ULM - Dashboard ("Quick access": Today + Weekly pulse)

Estado: fases 1-4 implementadas. Falta la prueba manual en el navegador.

## Resumen

Reemplaza el Dashboard mock por **Quick access**, con dos vistas intercambiables por botones (como View records):

- **Today** (por defecto): que tengo hoy, marcarlo ahi y registrar rapido.
- **Weekly pulse**: la semana entre dominios contra la anterior y el promedio de 4 semanas, con interpretacion opcional por IA.

Cada bloque aparece solo si el usuario tiene el permiso del dominio: sirve a cualquier invitado sin cambios. No es una grilla de KPIs (eso vive en Analytics).

## Como esta implementado

| Pieza | Donde |
|---|---|
| Pagina y vistas | `ulm-web/src/views/admin/DashboardPage.vue`, `components/dashboard/{TodayView,PulseView,PulseMetricCard}.vue` |
| Ruta | `dashboard/:view?` (`admin-dashboard`), sin permiso; `/admin` redirige ahi; vista invalida -> `replace` a `today` (D2). Menu "Quick access", icono `Zap` (D1) |
| API | `ulm-core/app/api/routes/dashboard.py`: `GET /dashboard/today`, `GET /dashboard/pulse?week_start=`, `POST /dashboard/pulse/interpretation` |
| Services | `dashboard_service.py` (agrega sobre los services de cada dominio, sin SQL propio), `dashboard_insight_service.py` |
| Tests | `test_dashboard.py` ("hoy" fijado con `get_clock`), `DashboardPage.spec.ts` |

- **Permisos**: router con permiso `None` en `PRIVATE_ROUTERS`; cada seccion se filtra por permiso en el service. `/today` y `/pulse` estan exceptuadas por nombre en `test_every_private_route_except_me_requires_a_permission`; la interpretacion exige `ai`. Sin ningun permiso de dominio: mensaje "ask the administrator".
- Piezas nuevas en otros dominios: `WeekRepository.list_overlapping`, `ChecklistAnalyticsService.points_by_day` (puntajes cerrados + semana abierta en vivo), `EnglishPracticeService.practice_times`/`last_practice_at`, `lib/time.formatClock`.

### Today

| Bloque | Permiso | Fuente |
|---|---|---|
| Fecha, festivos y fechas especiales (a todos, D4) + eventos personales | sesion / `planning` | `GET /dashboard/today` (D6: hacia falta un endpoint sin `planning`) |
| Tareas del checklist del dia (marcables, ocultas las de categorias deshabilitadas) + tareas de calendario (solo lectura: no tienen estado) | `planning` | endpoints existentes de checklist y `/calendar-tasks` |
| Quick add: un boton por tipo con permiso -> `quick-add/:type` | por tipo | — |
| Recordatorios: ultimo pesaje (resaltado desde 7 dias), ultima practica de English (desde 3 dias) | `weight`, `english` | `GET /dashboard/today` |

- Cada bloque carga y falla por separado. "Hoy" de las tareas = fecha del navegador; el del backend, en la zona del usuario.

### Weekly pulse

- **Endpoint de agregacion** (*backend-for-frontend*): el backend calcula todo en una respuesta; la interpretacion IA usa exactamente ese agregado.
- Semana **sabado-viernes** (`week_start_for`); `week_start` acepta cualquier dia; semana futura -> 422. Semana en curso marcada "In progress" con barra "Day N of 7" (D3).
- Promedio = 4 semanas anteriores. En checklist y peso una semana sin datos no cuenta; en gasto y sesiones de English, cero es dato.

| Seccion | Metricas | Permiso |
|---|---|---|
| Planning | Puntaje del checklist (% logrado / posible) | `planning` |
| Finanzas | Gasto semanal; categoria que mas subio vs su promedio; tasa de ahorro del mes recortada a hoy | `finances` |
| Peso | Promedio semanal | `weight` |
| English | Sesiones de practica | `english` |

- UI: anterior/siguiente sin pasar de la actual; color del cambio segun si subir es bueno (gasto malo, peso neutro).

### Interpretacion con IA

- `POST /dashboard/pulse/interpretation`: **recalcula el pulso en el servidor** (no acepta numeros del cliente, asi no sirve de chat libre), 1 llamada con `OPENAI_MODEL`, respuesta en español de 3-5 lineas (D7).
- Registra consumo en `ai_usage_events` (`feature = dashboard.pulse`). Boton explicito con la marca `ai-cost` de `BaseButton`, sin persistencia (D5).

## Siguientes pasos

1. **Prueba manual en el navegador**.
2. Tope de consumo IA por usuario: sigue abierto como F2 en la wish-list. Si el gasto molesta, cachear la interpretacion por usuario y semana.
3. Fuera de alcance por ahora: deteccion de huecos en los datos ("pendientes de registro"), widgets configurables. Study & review y Help siguen mock (F3).
