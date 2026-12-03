# ULM - Plan de inversiones (reemplazo de "interests")

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; decisiones abiertas en la seccion 8)
Rediseño desde cero del seguimiento de inversiones. Una IA lee mis extractos (Tyba, Nu, Lulo, la entidad que sea) y registra en ULM los periodos de cada producto; ULM calcula el rendimiento, genera el **ingreso neto** en incomes (como ingreso directo, por categoria/subcategoria), la **perdida** en expenses si la hay, y muestra en analytics como va cada inversion.

Relacionados: [PLAN-MCP.md](./PLAN-MCP.md) (canal de carga), [PLAN-NET-WORTH.md](./PLAN-NET-WORTH.md) (usa los saldos), [PLAN-CREDITS.md](./PLAN-CREDITS.md) (mismo patron de extractos), [data-import-guide.md](../technical/data-import-guide.md) (canal interino).

---

## 1. Por que deprecar "interests"

Hoy: `fn_user_interest_incomes` (un registro por fuente+subcategoria+mes con `amount`, `start/end_of_month_amount`, `deposits`, `withdrawals`), mezclado con los ingresos directos en `/incomes/summary` (UNION ALL, filtro `kind`).

| Problema | Consecuencia |
|---|---|
| Mezcla dos cosas: el **producto** (saldo, aportes) y el **ingreso** (rendimiento) | Incomes carga datos que no son ingresos; la analitica de inversiones no tiene donde vivir |
| `amount` se teclea, no se deriva | Puede no cuadrar con saldos y movimientos; sin validacion |
| Producto = subcategoria de ingreso | Un producto no tiene identidad propia (entidad, tipo, apertura/cierre); no hay donde colgar rentabilidad |
| Saldos opcionales | No se puede calcular rentabilidad de forma confiable |
| Sin perdidas | Un mes negativo (fondo de Tyba) no tiene representacion |

---

## 2. Principios

- **El producto es la entidad; el ingreso es una consecuencia.** El rendimiento lo calcula ULM con los saldos y movimientos, la IA solo extrae numeros.
- **La IA extrae, el codigo valida y calcula** (regla permanente: el LLM no calcula).
- **Incomes y expenses no se editan a mano para inversiones**: los registros generados son de solo lectura alli y se cambian desde el periodo de inversion (evita que diverjan).
- **Idempotente**: cargar el mismo extracto dos veces no duplica.
- Montos en COP v1.

---

## 3. Modelo de datos: opciones

### Opcion A - Periodos por producto (recomendada)

Un registro por producto y periodo (normalmente el mes del extracto) con saldo inicial, saldo final y flujos.

```
inv_user_products:  id, user_id, institution, name, kind, currency, opened_on, closed_on, status,
                    income_source_id, income_subcategory_id,   -- donde cae el rendimiento en incomes
                    loss_category_id                           -- donde cae la perdida en expenses
inv_user_periods:   id, user_id, product_id, period_start, period_end,
                    start_balance, end_balance, deposits, withdrawals,
                    fees, withholding_tax,                      -- comisiones y retencion si el extracto las da
                    net_result (calculado), return_pct (calculado),
                    income_id (FK nullable), expense_id (FK nullable),
                    source_label, raw JSONB (lo extraido, auditoria), note
                    UNIQUE (product_id, period_start)
```

- `kind`: `savings_pocket` (bolsillos/cajitas Nu, Lulo), `fund` (fondos Tyba), `cdt`, `stock`, `crypto`, `other`.
- Resultado del periodo: `net_result = end_balance - start_balance - deposits + withdrawals` (las comisiones y retenciones ya estan descontadas del saldo; se guardan aparte para analitica).
- Rentabilidad del periodo por **Dietz modificado**: `net_result / (start_balance + flujos ponderados por los dias que estuvieron invertidos)`. Concepto: aproxima la rentabilidad ponderada por tiempo sin necesitar el valor diario; importa porque un aporte grande el dia 28 no debe "diluir" la rentabilidad del mes. Si el extracto no da fechas de los flujos, se asume mitad de periodo.
- Anualizada en **EA** (efectivo anual, la convencion colombiana) para comparar productos y contra referencia (inflacion, tasa de CDT).

| Pro | Contra |
|---|---|
| Coincide con lo que trae un extracto (saldos y totales del mes) | No ve el detalle diario |
| La IA extrae pocos numeros: menos errores | Precision de rentabilidad aproximada si hay muchos flujos |
| Sirve para cualquier entidad | |

### Opcion B - Libro de movimientos

`inv_user_movements` (aporte, retiro, rendimiento, comision, retencion, compra/venta) por fecha; los periodos se derivan.

- Pro: rentabilidad exacta (TWR/XIRR), auditoria fina. Contra: la IA debe extraer cada linea (mas errores y mas tokens); muchos extractos no traen el detalle. **Como extension de A** (fase 4) para los productos donde valga la pena.

### Opcion C - Posiciones con unidades y precio

Unidades de fondo/acciones x precio. Solo si se invierte en acciones/ETF con frecuencia. Fuera de alcance.

**Recomendacion: A**, con B opcional despues sobre las mismas tablas.

---

## 4. Reflejo en incomes y expenses

Al guardar un periodo (en la misma transaccion):

| `net_result` | Efecto |
|---|---|
| > 0 | Crea/actualiza un `fn_user_direct_incomes` en la fuente/subcategoria del producto, fecha = `period_end`, `amount = net_result`, nota con el producto. FK en `income_id` |
| < 0 | Crea/actualiza un `fn_user_expenses` en `loss_category_id` (p. ej. categoria "Investment losses"), `amount = abs(net_result)`. FK en `expense_id` |
| = 0 | Nada |

- Re-guardar el periodo actualiza el registro vinculado (o lo cambia de lado si cambio el signo). Borrar el periodo borra el vinculado.
- En incomes/expenses esos registros se muestran con insignia "Investment" y **sin editar ni borrar**; link al periodo.
- Incomes muestra solo el ingreso final por categoria/subcategoria (lo pedido); los saldos y flujos solo en Investments.
- `fn_user_direct_incomes` / `fn_user_expenses` necesitan una columna `origin` (`manual`/`investment`/`credit`) o la FK inversa basta; ver I4.

Nota critica: un fondo que baja un mes es una perdida **no realizada**. Registrarla como gasto distorsiona la tasa de ahorro de ese mes (no salio plata). Es la decision I2.

---

## 5. Carga de extractos: opciones (canal)

| Canal | Como | Pro | Contra |
|---|---|---|---|
| **1. Claude + MCP** (recomendado, destino) | Subes el PDF a Claude (Code, Desktop o claude.ai); Claude extrae y llama a `ulm_record_investment_periods` con `dry_run=true`, te muestra la vista previa (resultado, rentabilidad, alertas), confirmas y lo vuelve a llamar con `dry_run=false` | El PDF no pasa por ULM ni por su API de IA (costo cero para ULM, lo paga la suscripcion); conversacional: corriges en el momento | Depende de [PLAN-MCP.md](./PLAN-MCP.md) fase 2 |
| 2. Script de import (interino) | Un agente lee el extracto y genera un script segun [data-import-guide.md](../technical/data-import-guide.md); se ejecuta con dry-run contra Neon | Ya existe el proceso; sirve hoy | Mas pasos; un script por carga |
| 3. Subida a ULM + extraccion con OpenAI | `POST /investments/statements` (PDF) -> texto -> LLM con salida estructurada -> vista previa en la UI | Todo dentro de ULM, sirve a cualquier usuario sin Claude | PDF con datos financieros en el backend y en OpenAI; costo por extracto; parseo de PDF; mas codigo |
| 4. Formulario manual | Pantalla de periodo (saldo inicial se precarga con el final del periodo anterior) | Sin IA; siempre disponible | Tecleo |

Recomendacion: **4 siempre** (es la misma API) + **2 ya** para migrar y probar + **1 como canal principal** cuando exista el MCP. **3 solo** si otros usuarios sin Claude lo necesitan.

### Validaciones deterministas (en el service, todos los canales)

- Continuidad: `start_balance` = `end_balance` del periodo anterior del producto (alerta, no error: hay extractos con cortes distintos).
- Periodos sin solapamiento ni huecos por producto (hueco = alerta).
- Resultado inverosimil (|rentabilidad mensual| > umbral por `kind`, p. ej. 3% en bolsillos) = alerta: probable error de extraccion.
- Producto inexistente: la tool devuelve los productos validos; crear un producto es una accion explicita aparte (`ulm_create_investment_product`), nunca implicita.

---

## 6. Analytics (`/admin/analytics/investments`)

- Por producto: saldo en el tiempo, aportes netos acumulados vs saldo (la brecha = lo ganado), rentabilidad mensual y EA de los ultimos 12 meses.
- Comparativo: ranking de productos por rentabilidad EA (ultimos 3/6/12 meses), resultado acumulado del año, comisiones y retenciones pagadas.
- Referencia opcional: inflacion o tasa de CDT ingresada a mano por año (sin integracion externa v1) para ver rentabilidad real.
- Composicion actual por entidad y `kind` (lo reusa [PLAN-NET-WORTH.md](./PLAN-NET-WORTH.md)).

---

## 7. Migracion desde interests (datos reales: no perder)

Hay datos reales 2026 (Lulo DEFAULT, Tyba MI CARRO). Expand/contract ([technical-design.md](../technical/technical-design.md)):

1. Deploy 1: tablas `inv_*` nuevas + script (con `--dry-run`) que crea un producto por cada fuente+subcategoria con intereses y un periodo por registro (saldos y flujos copiados; si falta saldo, el periodo queda con alerta) + el ingreso directo vinculado. Comparar totales: suma de `net_result` vs suma de `amount` viejos; las diferencias se listan para revisar a mano.
2. Deploy 2: la UI de incomes deja de ofrecer "Interest"; `/incomes/summary` deja de unir la tabla vieja.
3. Deploy 3 (despues de validar): drop de `fn_user_interest_incomes` y `fn_interest_incomes_tags`.

Ejecucion contra prod segun la regla de acceso a Neon (dry-run -> aprobacion -> commit).

---

## 8. Decisiones abiertas

| id | Tema | Opciones | Recomendacion |
|---|---|---|---|
| I1 | Modelo | A periodos / B movimientos | A |
| I2 | Perdidas no realizadas | Gasto cada mes que el resultado sea negativo / solo al cerrar o retirar (realizada) / neto anual | Mensual (lo pedido, simple y cuadra con el extracto), con el filtro "excluir inversiones" en la analitica de ingresos vs gastos para ver la tasa de ahorro sin ruido |
| I3 | Fecha del ingreso generado | `period_end` / dia 1 del mes | `period_end` (como el directo de salario) |
| I4 | Marca de origen en incomes/expenses | Columna `origin` / solo FK inversa desde `inv_user_periods` | Columna `origin` (consulta simple para la insignia y el filtro) |
| I5 | Granularidad de productos en Nu (cajitas) | Una cajita = un producto / Nu = un producto | Una por cajita si el extracto las separa; las metas (MI CARRO) son productos |
| I6 | Retencion en la fuente | Parte del resultado neto / registrarla tambien como gasto (impuestos) | Solo en el periodo (analitica); no duplicar como gasto |
| I7 | Canal 3 (OpenAI en ULM) | Hacer / no | No por ahora |

---

## 9. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | Modelo `inv_*` + service con calculo y validaciones + reflejo en incomes/expenses (`origin`, solo lectura) + formulario manual + tests | Pendiente |
| 2 | Migracion de interests (expand/contract, seccion 7) | Pendiente |
| 3 | Analytics de inversiones | Pendiente |
| 4 | Carga por Claude + MCP (`ulm_list_investment_products`, `ulm_create_investment_product`, `ulm_record_investment_periods` con `dry_run`) | Pendiente (depende de [PLAN-MCP.md](./PLAN-MCP.md)) |
| 5 | Opcional: movimientos (opcion B) por producto | Pendiente |
