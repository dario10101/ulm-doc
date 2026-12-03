# ULM - Plan de patrimonio (net worth)

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; decisiones abiertas en la seccion 6)
Ver mi patrimonio neto (activos - pasivos) en el tiempo, su composicion y su liquidez. Consume [PLAN-INVESTMENTS.md](./PLAN-INVESTMENTS.md) y [PLAN-CREDITS.md](./PLAN-CREDITS.md); lo que no cubren se valora a mano.

---

## 1. Que debe responder

- Cuanto valgo neto hoy y como evoluciono mes a mes.
- Que parte es liquida (disponible en dias) vs iliquida (carro, inmueble).
- Composicion: cuentas, inversiones, bienes, deudas.
- Indicadores: deuda / activos, meses de gastos cubiertos por lo liquido (*fondo de emergencia*), crecimiento del patrimonio vs ahorro del periodo (cuanto vino de ahorrar y cuanto de rendimientos/valorizacion).

---

## 2. Modelo: items + valoraciones

```
nw_user_items:       id, user_id, side (asset|liability), class, name, liquidity (liquid|semi|illiquid),
                     valuation (linked|manual), linked_kind (investment_product|credit|null), linked_id,
                     currency, status, opened_on, closed_on
nw_user_valuations:  id, item_id, as_of (fin de mes), value, note      -- solo items manuales
                     UNIQUE (item_id, as_of)
```

- `class`: `bank_account`, `investment`, `vehicle`, `real_estate`, `receivable` (plata que te deben), `other_asset`; `loan`, `credit_card`, `other_liability`.
- **Items vinculados no guardan valor**: una inversion toma el `end_balance` del ultimo periodo <= mes ([PLAN-INVESTMENTS.md](./PLAN-INVESTMENTS.md)); un credito, el `balance_after` del ultimo pago ([PLAN-CREDITS.md](./PLAN-CREDITS.md)). Un solo lugar por dato.
- **Items manuales**: cuentas bancarias (saldo a fin de mes), carro, inmueble, deudas informales. El valor vigente se arrastra hasta la siguiente valoracion (marcado "desactualizado" si pasa de N meses).
- Vehiculo: valoracion manual; opcional depreciacion lineal sugerida (fase 3), nunca automatica sin confirmar.

### Calcular vs guardar el patrimonio mensual

| Opcion | Pro | Contra |
|---|---|---|
| **Calcular al vuelo** (recomendada) | Siempre coherente con los modulos; corregir un extracto viejo corrige la historia | Consulta mas compleja (ultimo valor <= mes por item) |
| Snapshot mensual guardado | Consulta trivial, historia "congelada" | Se desincroniza al corregir datos; hay que re-generar |

Calcular. Si la consulta pesa, una vista materializada se agrega despues sin cambiar el modelo.

---

## 3. Flujo mensual: "cierre financiero"

El patron que une inversiones, creditos y patrimonio (y la razon de diseñar los tres juntos):

1. A fin de mes juntas los extractos (Tyba, Nu, Lulo, banco, creditos).
2. En una conversacion con Claude (con el MCP de ULM): los subes, Claude extrae y llama a las tools con `dry_run`, revisas la vista previa consolidada, confirmas.
3. ULM registra periodos de inversion (-> incomes/expenses), pagos de credito, saldos de cuentas manuales.
4. Ves el patrimonio del mes y el cambio vs el anterior.

Podria ser un *prompt* MCP ("cierre financiero de <mes>") y una tarea recurrente de calendario. Ver [PLAN-MCP.md](./PLAN-MCP.md).

---

## 4. Vistas (`/admin/analytics/net-worth`)

- Linea: patrimonio neto mensual + activos y pasivos.
- Apilado: composicion por `class`; filtro liquido/iliquido.
- Tabla del mes: items con valor, fuente (vinculado/manual) y antigüedad de la valoracion.
- Puente del mes (*waterfall*): patrimonio anterior + ahorro (ingresos - gastos) + rendimientos netos + valorizaciones manuales - (nada mas) = patrimonio actual; la diferencia no explicada se muestra (detecta datos faltantes).
- Indicadores de la seccion 1.

---

## 5. Alcance y genericidad

- COP v1. Activos en USD (cuenta o broker): `currency` existe desde el inicio; la conversion con tasa manual por mes llega cuando haga falta.
- Genericidad Alta si los items son libres; no asumir entidades colombianas en el modelo (solo en los nombres que pone el usuario).

---

## 6. Decisiones abiertas

| id | Tema | Recomendacion |
|---|---|---|
| W1 | Calcular vs snapshot | Calcular |
| W2 | Saldos de cuentas bancarias | Manual mensual (en el cierre); conectar bancos (open finance) fuera de alcance |
| W3 | Vincular metodos de pago de expenses a cuentas del patrimonio | No en v1: el metodo de pago describe como pagaste, no un saldo |
| W4 | Metas (MI CARRO) | Fuera de v1; despues: meta = monto objetivo + fecha sobre uno o varios items |
| W5 | Orden | Inversiones -> creditos -> patrimonio. La fase 1 (manual) puede ir antes si se quiere la cifra ya |

---

## 7. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | Items y valoraciones manuales + patrimonio calculado + vista de linea y composicion | Pendiente |
| 2 | Items vinculados a inversiones y creditos | Pendiente (depende de los dos planes) |
| 3 | Puente del mes, indicadores, aviso de valoraciones viejas, depreciacion sugerida | Pendiente |
| 4 | Tools MCP para el cierre (`ulm_set_account_balances`, `ulm_get_net_worth`) + prompt "cierre financiero" | Pendiente |
