# Pendientes e ideas

**Pendientes**: hay que hacerlos o corregirlos. **Ideas**: por evaluar. Lo tecnico va en [technical-pending.md](../technical/technical-pending.md).

## Pendientes

| id | Pendiente | Por que |
|---|---|---|
| F2 | **Control transversal de gasto de tokens** | La base existe (`ai_usage_events`), pero `/ai/ask` no registra consumo y no hay tope por usuario (English y la interpretacion del pulso del dashboard registran, sin tope). Con ~5-10 USD de creditos. **Decision (2026-11-16): bloqueante para liberar la app a cualquier usuario** (no solo para dar permisos de IA). Plan: [PLAN-AI-CREDITS.md](../plans/PLAN-AI-CREDITS.md). |
| F3 | **Decidir que hacer con Study & review y Help** | Son mock (D15). El Dashboard ya tiene plan: [PLAN-DASHBOARD.md](../technical/functionalities/PLAN-DASHBOARD.md); Study & review: [PLAN-NOTES.md](../plans/PLAN-NOTES.md). |
| F4 | Tareas de calendario ocultas en silencio al deshabilitar su categoria (D10) | Perdida de visibilidad de datos sin aviso. |
| F5 | Cambiar zona horaria del usuario (D19) | Decision de producto: preservar hora de pared o instante. |
| F6 | `FilterPanel` con etiquetas que no filtran (D15) | UI que miente. |
| F7 | Escala vertical del grafico de tendencia de peso configurable por usuario | Hoy fija en 60-80 kg (`Y_DOMAIN` en `WeightTrendPage.vue`); pesos fuera del rango se recortan al borde. Hacerla un parametro de usuario (o derivarla de sus datos). |

## Ideas

| Idea | Nota critica |
|---|---|
| Insights IA por dominio (`<dominio>.ai`) | Roadmap acordado: 5-10 botones deterministas (agregados -> 1 llamada LLM), luego agente con tool calling. El permiso existe, la funcionalidad no. |
| Trabajo futuro de English y blog | Listado en "Siguientes pasos" de [ENGLISH-TEACHER-PLAN.md](../technical/functionalities/ENGLISH-TEACHER-PLAN.md) y en "Siguientes pasos" de [PLAN-BLOG.md](../technical/functionalities/PLAN-BLOG.md). No se duplica aqui. |
