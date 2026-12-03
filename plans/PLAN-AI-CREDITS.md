# ULM - Plan de control transversal de gasto de tokens

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; decisiones abiertas en la seccion 6)
Controlar lo que gasta ULM en IA (por usuario y global) y, aparte, tener visibilidad de mi gasto personal en proveedores de IA. Implementa **F2** de la wish-list (bloqueante para liberar la app a cualquier usuario) y resuelve **T3**.

---

## 1. Punto de partida

| Pieza | Estado |
|---|---|
| `ai_usage_events` + `AiUsageRecorder` (`app/services/ai_usage_service.py`) | Existe: tokens, segundos de audio, costo estimado por evento; es el *chokepoint* (D6/D7/D23 de English) |
| Registran consumo | English (banco, feedback, speech), interpretacion del pulso del dashboard |
| No registra | `/ai/ask` (**T3**) |
| Topes | Ninguno: ni por usuario ni global |
| Creditos de la cuenta OpenAI | ~5-10 USD |
| MCP | No gasta IA de ULM (el modelo lo paga el cliente); ver [PLAN-MCP.md](./PLAN-MCP.md) seccion 7 |

---

## 2. Niveles de control

```
[Usuario] --tope por usuario--> [ULM] --tope global--> [Proyecto OpenAI] --limite del proveedor--> $$
```

1. **Por usuario** (en ULM): cuanto puede gastar cada usuario por mes.
2. **Global** (en ULM): interruptor que corta toda IA si el gasto del mes supera X USD; protege si hay un bug o un abuso.
3. **Proveedor** (fuera de ULM): limite/alerta de presupuesto del proyecto en la consola de OpenAI y una API key por entorno. Ultima linea de defensa, gratis; verificar las opciones vigentes de la consola.

---

## 3. Opciones para el tope por usuario

| Opcion | Como | Pro | Contra |
|---|---|---|---|
| **A. Presupuesto mensual en creditos** (recomendada) | `ai_user_budgets` (user_id, monthly_credits); 1 credito = 0,001 USD (D23: saldo en creditos, no tokens). Gastado = suma de `ai_usage_events` del mes | Simple; se reinicia solo; sin tabla de saldo que reconciliar | No acumula lo no usado |
| B. Saldo prepago (ledger) | `ai_credit_ledger` con recargas (+) y consumos (-) | Modelo de "billetera", sirve si un dia se cobra | Mas tablas y reglas; innecesario sin cobro |
| C. Cuotas por funcionalidad | N feedbacks/dia, N transcripciones/dia | Facil de entender para el usuario | Rigido; no refleja costo real |

Recomiendo **A + topes diarios solo para lo caro** (C acotado, p. ej. transcripciones) si se ve abuso.

### Como se aplica (el chokepoint)

- Nuevo `AiBudgetGuard.check(user_id, feature, estimated_cost)` **antes** de cada llamada pagada, junto al recorder. Sin saldo -> error de dominio `AiBudgetExceeded` -> 402/429 con mensaje claro.
- Costo estimado previo: `max_output_tokens * precio_salida + tokens_de_entrada_estimados * precio_entrada` (catalogo de `ai_models.py`). Se permite un sobregiro de a lo sumo una llamada.
- Concurrencia: dos llamadas simultaneas pueden pasar el chequeo. Aceptado (el sobregiro esta acotado); concepto: *race condition* benigna, no vale un lock.
- Test guardian: falla si un service llama a `TextGenerator`/`SpeechTranscriber` sin pasar por guard + recorder (como `test_permissions.py`).
- Admin: presupuesto por defecto en config para usuarios nuevos, editable por usuario en Settings -> Users; el admin puede tener tope propio o ilimitado.

### UI

- `AiActionButton` (previsto en English): muestra que consume, se deshabilita sin saldo con tooltip.
- Settings -> AI usage: gastado del mes / tope, por funcionalidad y por mes (grafico simple).
- Admin: gasto por usuario y global del mes, eventos recientes.

---

## 4. Gasto personal transversal (fuera de ULM, opcional)

Lo que gastas tu en IA en total: suscripciones (Claude, ChatGPT) + API (OpenAI de ULM, otras).

| Fuente | Como obtenerlo | Esfuerzo |
|---|---|---|
| Suscripciones | Son gastos fijos: registrarlas en expenses (categoria "AI") | 0 |
| OpenAI API | Ya esta en `ai_usage_events` para ULM; para otras keys, la API de costos de la organizacion (requiere admin key; verificar) | Bajo |
| Claude Code | `/usage` en la sesion; herramientas comunitarias que leen los logs locales (p. ej. `ccusage`) | 0 |
| Anthropic API (si la usas) | API de uso y costo de la organizacion (admin key; verificar) | Bajo |

Recomendacion: suscripciones como gastos ya; un panel unificado en ULM **no** hasta que haya gasto variable relevante fuera de ULM.

---

## 5. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | T3: `/ai/ask` registra en `ai_usage_events`; limite/alerta de presupuesto en la consola de OpenAI; key por entorno | Pendiente |
| 2 | Tope global (config `AI_GLOBAL_MONTHLY_USD`) + `AiBudgetGuard` + test guardian | Pendiente |
| 3 | Presupuesto por usuario (opcion A) + Settings -> AI usage + vista admin | Pendiente |
| 4 | `AiActionButton` en todas las acciones pagadas; topes diarios si hace falta | Pendiente |

Fases 1-3 cierran F2 (requisito para abrir la app).

---

## 6. Decisiones abiertas

| id | Tema | Recomendacion |
|---|---|---|
| K1 | Opcion de tope por usuario | A (mensual en creditos) |
| K2 | Valor del credito | 1 credito = 0,001 USD |
| K3 | Presupuesto por defecto de un usuario nuevo | Bajo (p. ej. 0,50 USD/mes); el admin lo sube |
| K4 | Que pasa al agotar | Bloquear la accion; nunca degradar en silencio a otro modelo |
| K5 | Tope del admin | Ilimitado por usuario, sujeto al tope global |
