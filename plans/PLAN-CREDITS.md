# ULM - Plan de seguimiento de creditos

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; decisiones abiertas en la seccion 6)
Seguir cada credito (consumo, vehiculo, hipotecario, libranza; tarjetas despues): saldo de capital, intereses pagados, plan de pagos proyectado vs real, fecha estimada de fin y simulacion de abonos extra. Los datos salen de los extractos, con el mismo patron que [PLAN-INVESTMENTS.md](./PLAN-INVESTMENTS.md).

Relacionados: [PLAN-NET-WORTH.md](./PLAN-NET-WORTH.md) (los saldos son pasivos), [PLAN-MCP.md](./PLAN-MCP.md) (carga por Claude).

---

## 1. Que debe responder

- Cuanto debo hoy por credito y en total, y cuando termino de pagar cada uno.
- Cuanto he pagado en intereses y seguros (lo que "cuesta" la deuda) vs capital.
- Si abono X extra, cuanto ahorro en intereses y cuantos meses menos (reducir plazo) o cuanto baja la cuota (reducir cuota).
- Cual credito conviene prepagar primero (mayor tasa EA = *avalanche*; menor saldo = *snowball*).
- Que cuota viene y cuando (aviso en calendario).

---

## 2. Modelo de datos (prefijo `crd_`)

```
crd_user_credits:   id, user_id, lender, name, kind (consumer|vehicle|mortgage|payroll|credit_card|other),
                    principal, disbursed_on, rate_ea, term_months, payment_day,
                    amortization (french|constant_principal|manual),
                    monthly_insurance, monthly_fees, expense_category_id, status (active|paid_off|archived)
crd_user_payments:  id, user_id, credit_id, paid_on, total, principal, interest, insurance, fees,
                    extra_principal, balance_after, expense_id (FK nullable), source_label, raw JSONB
                    UNIQUE (credit_id, paid_on, total)   -- idempotencia de cargas repetidas
crd_user_rate_changes (fase 3, tasa variable): credit_id, effective_on, rate_ea
```

- **Plan proyectado** (tabla de amortizacion): se **calcula**, no se guarda. Sistema frances (cuota fija) por defecto: tasa mensual `i = (1 + EA)^(1/12) - 1`; cuota `= P * i / (1 - (1+i)^-n)`. Concepto: en cuota fija los primeros pagos son casi todo interes; por eso un abono a capital temprano ahorra mucho.
- **Real**: los pagos registrados. El saldo vigente es `balance_after` del ultimo pago (el del extracto manda sobre el calculado; la diferencia se muestra como alerta: seguros, tasa variable, error de carga).
- Tasa en EA siempre; si el extracto trae MV (mensual vencida) se convierte al cargar.

---

## 3. Relacion con expenses (el punto delicado)

Contablemente, solo **intereses + seguros + comisiones** son gasto; el **capital** reduce un pasivo (es como ahorrar). Hoy registras la cuota completa como gasto.

| Opcion | Como | Pro | Contra |
|---|---|---|---|
| **A. Flujo de caja** (recomendada) | La cuota completa como un gasto en la categoria del credito (como hoy); el desglose vive en `crd_user_payments` | Coherente con como ya registras y con la analitica de gastos (salida de plata real) | La tasa de ahorro trata el capital como gasto |
| B. Contable | Solo intereses+seguros+comisiones como gasto; el capital no | "Gasto real" del credito; tasa de ahorro correcta | Rompe la serie historica de gastos; dos registros por cuota o ninguno |

Recomiendo **A**: expenses es una vista de flujo de caja; la vision contable la da [PLAN-NET-WORTH.md](./PLAN-NET-WORTH.md) (el capital pagado sube el patrimonio). Sin doble conteo: el patrimonio se calcula con saldos, no con gastos.

- Si el pago se carga desde el credito, crea el gasto vinculado (`expense_id`, `origin = credit`, solo lectura en expenses, igual que inversiones).
- Si la cuota ya estaba registrada como gasto a mano, la carga permite **vincular** un gasto existente en vez de crear otro (evita duplicados con el historico importado).

---

## 4. Funcionalidades

| Funcionalidad | Fase |
|---|---|
| CRUD de creditos + registro de pagos (manual) + saldo vigente | 1 |
| Tabla de amortizacion proyectada vs real, intereses pagados acumulados, fecha estimada de fin | 1 |
| Simulador de abono extra (reducir plazo vs reducir cuota), sin guardar | 2 |
| Comparador de prepago entre creditos (avalanche/snowball) | 2 |
| Cuota proxima como tarea de calendario (reusa `cld_task`) | 2 |
| Carga de extractos por Claude + MCP (`ulm_record_credit_payments` con `dry_run`) | 3 |
| Tasa variable (hipotecario UVR/IBR) | 3 |
| Tarjetas de credito: extracto mensual (saldo, pago minimo, intereses, compras diferidas) | 4 |

Tarjetas al final a proposito: cada compra es un mini credito con sus cuotas, y las compras ya se registran como gastos con metodo de pago "tarjeta": modelarlas bien es otro proyecto. En fase 4 basta con el **saldo** del extracto (para el patrimonio) e intereses cobrados.

---

## 5. Carga de extractos

Mismo esquema de canales y validaciones que [PLAN-INVESTMENTS.md](./PLAN-INVESTMENTS.md) seccion 5: manual siempre; script interino; Claude + MCP como canal principal. Validaciones:

- `principal + interest + insurance + fees + extra_principal = total` (tolerancia de redondeo).
- `balance_after` = saldo anterior - principal - extra_principal (alerta si no cuadra).
- Interes del mes coherente con saldo x tasa (alerta si se desvia >5%: posible cambio de tasa o error).

---

## 6. Decisiones abiertas

| id | Tema | Recomendacion |
|---|---|---|
| C1 | Gasto por cuota completa (A) o contable (B) | A |
| C2 | Guardar la tabla proyectada o calcularla | Calcularla (cambia con cada abono; guardar = invalidar) |
| C3 | Tarjetas de credito en este modulo | Si, pero fase 4 y solo saldo/intereses |
| C4 | Credito como "metodo de pago" | No: el metodo de pago es como pagas (debito); el credito es el destino |
| C5 | Prefijo | `crd_` |

---

## 7. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | Modelo + pagos manuales + amortizacion proyectada vs real + vinculo con gastos | Pendiente |
| 2 | Simuladores + aviso de cuota en calendario | Pendiente |
| 3 | Carga por MCP + tasa variable | Pendiente |
| 4 | Tarjetas de credito (saldo e intereses) | Pendiente |
