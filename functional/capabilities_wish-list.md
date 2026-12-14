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
| F7 | Escala vertical del grafico de tendencia de peso configurable por usuario | Hoy fija en 60-80 kg (`Y_DOMAIN` en `WeightTrendPage.vue`); pesos fuera del rango se recortan al borde. Selector de escala en la propia pagina: arranca con una por defecto (derivada de sus datos) y la elegida queda guardada por usuario (parametro de usuario, no localStorage). |
| F8 | Borrar una tarea multi-dia del template en todos sus dias (opcional) | Hoy borrar en un dia solo separa ese dia de la fila (`template_task_service.py`, `day` en DELETE). Agregar la opcion "borrar en todos los dias" al eliminar. |
| F9 | Reordenar tareas (subir/bajar) en Manage template | Las tareas de template no tienen campo de orden (se muestran por creacion): requiere columna `position` + migracion. Evaluar si tambien en el checklist semanal (`ChecklistsPage.vue`, hoy orden fijo por estado). |

## Ideas

| Idea | Nota critica |
|---|---|
| Insights IA por dominio (`<dominio>.ai`) | Roadmap acordado: 5-10 botones deterministas (agregados -> 1 llamada LLM), luego agente con tool calling. El permiso existe, la funcionalidad no. |
| Estudio: reactivar cursos previos hechos sin metodo | Para [PLAN-STUDY.md](../plans/PLAN-STUDY.md). No re-tomar el curso ni reconstruir notas completas: diagnostico por preguntas (*pretest*) y documentar solo los huecos que aparezcan. Si no se usa hoy, no vale la pena reactivarlo. |
| Estudio: flujo ligero para clases menos relevantes | Para [PLAN-STUDY.md](../plans/PLAN-STUDY.md). Saltar la explicacion oral: resumen corto + 1-3 tarjetas. El riesgo es que el flujo ligero se vuelva el flujo por defecto. |
| Estudio: podcast para repasar temas | Para [PLAN-STUDY.md](../plans/PLAN-STUDY.md). Escuchar es repaso pasivo (poca recuperacion activa): complemento, no reemplazo de las tarjetas. Probar primero sin codigo (p. ej. NotebookLM sobre la KB) antes de construir algo con TTS. |
| Trabajo futuro de English y blog | Listado en "Siguientes pasos" de [ENGLISH-TEACHER-PLAN.md](../technical/functionalities/ENGLISH-TEACHER-PLAN.md) y en "Siguientes pasos" de [PLAN-BLOG.md](../technical/functionalities/PLAN-BLOG.md). No se duplica aqui. |
