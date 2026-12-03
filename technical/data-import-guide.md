# Guia para importar datos desde Excel (gastos, peso, historial de checklists)

Para un agente que **genera** scripts de insercion a partir de archivos Excel del usuario. Ese agente **no tiene acceso a la base**: entrega el script, y Claude Code (en el workspace `unified-lm`, con credenciales de Neon) lo ejecuta. Los Excel no pasan por las validaciones de la API, asi que el script debe aplicar a mano las reglas que la API aplicaria.

Verificado contra prod el 2026-11-30 (migracion Alembic `f3a91c5d7e20`). Si el esquema cambio, la fuente de verdad son los modelos en `ulm-core/app/db/models/` (`finance.py`, `weight.py`, `checklist.py`), los schemas en `ulm-core/app/schemas/` y, para checklists, `WeekService.close_week` en `ulm-core/app/services/week_service.py`.

## 1. Reparto de trabajo

| Quien | Hace |
|---|---|
| **Agente generador** (este documento) | Lee el Excel, limpia y normaliza los datos, mapea valores a los catalogos de la seccion 5 y entrega **un script Python autocontenido** + un resumen (filas, totales, mapeos y dudas). No se conecta a la base y no conoce ids |
| **Claude Code** (ejecutor) | Revisa el script, lo corre en modo prueba (rollback), muestra el resultado al usuario y solo con su aprobacion lo corre con `--commit` |
| **Usuario** | Resuelve las dudas (valores sin mapeo, fechas ambiguas, duplicados) y aprueba el commit |

Como el agente generador no ve la base, **todo lo que depende del estado actual de la base** (ids, duplicados, catalogos que cambiaron) lo resuelve el script **al ejecutarse**, y aborta si algo no calza.

## 2. Destino (para que el script sepa a donde va)

| Dato | Valor |
|---|---|
| Base | Neon, base `ulm_db` (prod, con datos reales) |
| Credencial | El script la lee de `C:\Users\AsusTUF\Documents\Code\unified-lm\local\neon.env`, variable `NEON_DATABASE_URL` (ver seccion 9). **Nunca** poner credenciales en el script ni imprimir la URL |
| Rol con el que corre | `claude_writer`: SELECT en todo; INSERT/UPDATE salvo `alembic_version`; **sin DELETE** |
| Usuario dueño de los datos | `rddc0321@gmail.com`. El script resuelve el `id` por email; no hardcodearlo. Timezone: `America/Bogota` |
| Runtime | Python 3.12 con `psycopg2` (venv de `ulm-core`). Solo libreria estandar + `psycopg2`: sin pandas ni openpyxl en el script |

No hay DELETE: un insert equivocado no se deshace desde un script. De ahi el contrato de la seccion 3.

## 3. Contrato del script (obligatorio)

1. **Un solo archivo `.py`**, nombrado `import_<entidad>_<origen>_<yyyymmdd>.py` (ej. `import_expenses_nequi_20261125.py`). Va en `unified-lm/local/imports/`, fuera de git, porque contiene datos personales reales.
2. **Datos embebidos y ya normalizados**: el script no lee el Excel (el ejecutor puede no tenerlo). Incluir las filas como una lista de tuplas o dicts con los valores ya limpios: fechas `date(...)`, montos `Decimal("...")`, textos ya en mayusculas donde corresponda y catalogos **por nombre**, no por id. Cada fila con un comentario o campo `src` con la fila original del Excel (`hoja!fila`) para rastrear errores.
3. **Por defecto es dry-run**: hace todo dentro de una transaccion y termina con `ROLLBACK`. Solo con el flag `--commit` hace `COMMIT`. Todo en **una sola transaccion**: o entra todo, o nada.
4. **Valida antes de insertar** y **aborta sin insertar nada** (exit code != 0, con la lista de problemas) si:
   - el usuario no existe;
   - un nombre de catalogo no existe para el usuario, o existe pero esta `DISABLED` (seccion 5);
   - hay solapamiento con datos existentes (seccion 7), salvo que se pase `--allow-overlap` (no aplica a checklists: ahi el solapamiento siempre aborta).
5. **Imprime un resumen**: filas a insertar por tabla, suma de montos (o rango de pesos, o `score / points_possible` por semana), rango de fechas, catalogos que crearia y una muestra de 5 filas. Al final imprime claramente `DRY-RUN: ROLLBACK` o `COMMIT`.
6. **Idempotencia defensiva**: si se corre dos veces con `--commit`, la segunda vez debe abortar por solapamiento, no duplicar.
7. **Consultas parametrizadas** (`%s`), nunca f-strings con valores del Excel: un nombre con `'` rompe el SQL, y es la puerta a SQL injection.
8. **Catalogos nuevos**: el script no los crea por iniciativa propia. Si el usuario aprobo crear alguno, el agente lo declara en una constante explicita (`NEW_CATALOG_ITEMS = [...]`) y el script los crea en la misma transaccion, antes de los registros (seccion 5).

Junto al script, el agente entrega un resumen en texto con:
- filas leidas, filas saltadas y por que;
- el mapeo Excel -> catalogo aplicado;
- las dudas abiertas.

**Si hay dudas sin resolver, no entregar el script:** preguntar primero.

## 4. Reglas de limpieza (las aplica el agente generador al normalizar)

- **Mayusculas**: solo en los campos de la tabla de abajo.
- **Texto**: `strip()` y colapsar espacios internos repetidos. Conservar tildes y `Ñ` (la base es UTF-8; `"piña".upper()` en Python da `"PIÑA"`). No "limpiar" acentos. El `.py` debe guardarse en UTF-8.
- **Celdas vacias**: `note` o `detail` vacios se guardan como `None` (`NULL`), no como `''`.
- **Montos**: en COP. Usar `Decimal`, **nunca `float`**: `float` introduce errores de redondeo binario (`0.1 + 0.2 != 0.3`), y por eso las columnas son `Numeric`. Redondear a 2 decimales. Si el Excel trae el monto como texto, el formato es colombiano: `.` separa miles y `,` decimales (`1.250.000,50`). Si viene como numero de Excel, ya es numerico: no reinterpretar los puntos. Quitar `$` y espacios.
- **Fechas**: las columnas son `date`, no `datetime`. Si el Excel trae fecha y hora, quedarse con la fecha (hora de Colombia, sin convertir a UTC). Cuidado con fechas que Excel guarda como texto `dd/mm/yyyy`: no confundirlas con `mm/dd`. Ante una fecha ambigua (dia <= 12), validar contra el resto del archivo o preguntar.
- **Filas basura**: saltar filas vacias, filas de totales o subtotales y encabezados repetidos, y reportarlas en el resumen.

### Campos que van en MAYUSCULAS

La API las convierte al guardar; el agente debe hacer lo mismo (`.upper()` despues de `strip()`).

| Tabla.campo | Regla |
|---|---|
| `fn_user_expenses.name` | Siempre en mayusculas. Si viene vacio, usar el nombre de la categoria en mayusculas (mismo criterio que el import anterior, `ulm-core/scripts/import_expenses_xlsx.py`) |
| `fn_user_tags.name` | Siempre en mayusculas (al crear un tag nuevo). Hay un tag legado `car` en minusculas: el script lo encuentra igual porque busca sin distinguir mayusculas |

**No** pasar a mayusculas: `note`, nombres de catalogo (categorias de gasto como `Food`, metodos de pago como `Cash`, categorias de checklist como `Health`) ni nombres de tareas de checklist. Escribirlos tal cual aparecen en la seccion 5 o en el Excel.

## 5. Catalogos: mapear por nombre, resolver en ejecucion

Gastos y checklists apuntan a catalogos **por usuario**. El agente mapea los valores del Excel a los **nombres** de abajo. El script resuelve los ids al ejecutarse, filtrando siempre por `user_id`.

- **Busqueda sin distinguir mayusculas**: `lower(name) = lower(%s)`. La API trata `Food` y `food` como el mismo item. En los catalogos de finanzas la base **no** lo impide (su indice unico distingue mayusculas), asi que un INSERT descuidado crearia un duplicado que parte los reportes en dos. Por la misma razon, antes de crear un catalogo nuevo, el script comprueba que no exista ya con otro casing.
- Para registros nuevos solo sirven items con `status = 'ENABLED'`. **Excepcion: historial de checklists** (ver 6.3), que si puede apuntar a categorias `DISABLED`.
- **Valor del Excel sin equivalente claro en la lista: preguntar al usuario antes de generar el script.** Puede ser un sinonimo de uno existente (mapearlo) o algo nuevo (crearlo con su aprobacion). Dejar el mapeo como un diccionario explicito al inicio del script (ej. `CATEGORY_MAP = {"Mercado": "Groceries", ...}`), como `ACCOUNT_TO_PAYMENT_METHOD` en `import_expenses_xlsx.py`.
- Para crear catalogos aprobados (`NEW_CATALOG_ITEMS`):
  - Categorias de gasto y metodos de pago: requieren `icon_key` (icono lucide en kebab-case) y `color_key`. Usar solo llaves que existan en `ulm-web/src/config/financeVisuals.ts` (ej. iconos `shopping-cart`, `utensils`, `car`, `house`, `gift`, `plane`, `piggy-bank`, `landmark`). Si el agente no tiene ese archivo, dejar la llave como duda para el ejecutor.
  - Tags: `name` en mayusculas y `color_key`.
  - Categorias de checklist: ver 6.3.

Catalogos del usuario al **2026-11-30**. Pueden cambiar; el script igual los valida al correr.

- **Categorias de gasto:** Health, Leisure, Apt building, Food, Education, Gifts, Groceries, Family, Workout, Transportation, Other, BG, Dance, Clothes, Grouth, Personal Presentation, Subs, Travels, Credit Card, Car Diy project, IA, Apt credit, Gray rage, Investments losses.
- **Metodos de pago:** Cash, Bank transfer, Credit card, PSE.
- **Tags:** `car`, `APTO`.
- **Categorias de checklist** (`cl_user_categories`, en orden de prioridad): Health (1), Work (2), Personal (3), Hobbies (4), Study (5). Todas `ENABLED`.

## 6. Entidades

En todas: no enviar `id` (lo asigna la secuencia). En gastos y peso, mandar **`created_at = now()` explicito**: es NOT NULL y **no tiene default en la base** (el default vive en SQLAlchemy), asi que un INSERT sin el falla. `updated_at` queda `NULL`.

### 6.1 Gastos: `fn_user_expenses`

| Columna | Tipo | Regla |
|---|---|---|
| `user_id` | int | Resuelto por email |
| `name` | varchar(200) | Mayusculas; obligatorio (si viene vacio, usar el nombre de la categoria) |
| `amount` | numeric(14,2) | `> 0` |
| `recorded_on` | date | Fecha del gasto |
| `note` | text | Opcional, max 2000 caracteres |
| `category_id` | int | Desde el nombre, en `fn_user_expenses_categories` |
| `payment_method_id` | int | Desde el nombre, en `fn_user_payment_methods` |
| `created_at` | timestamptz | `now()` |

Tags (opcionales): una fila por tag en `fn_expenses_tags(expense_id, tag_id)`. Usar `INSERT ... RETURNING id` para obtener el `expense_id`.

### 6.2 Peso: `user_weights`

| Columna | Tipo | Regla |
|---|---|---|
| `weight_kg` | numeric(5,2) | `> 0`, maximo `999.99`. En **kg**: si los valores parecen libras (ej. > 150 para un adulto), preguntar antes de convertir |
| `recorded_on` | date | Fecha del pesaje |
| `note` | varchar(500) | Opcional |
| `created_at` | timestamptz | `now()` |

La base no impide dos pesajes el mismo dia, pero en un import un dia repetido casi siempre es una fila duplicada: el agente lo reporta como duda.

### 6.3 Historial de checklists (semanas cerradas)

Se importan **solo semanas ya cerradas, con los puntajes ya calculados en el Excel**. Se insertan **tal cual**: el script no recalcula puntajes, no aplica bono y no "corrige" valores. Si algo no cuadra (ver validaciones), se reporta como duda; no se ajusta en silencio.

**Que guarda la app al cerrar una semana** (lo que replica el import):

| Tabla | Una fila por | Se importa |
|---|---|---|
| `cl_user_weeks` | semana | Siempre: rango de fechas, `closed`, `closed_date` y `score` total |
| `cl_week_category_day_score` | semana x categoria x dia | Siempre. **Es lo que leen los graficos de analytics** para semanas cerradas |
| `cl_week_tasks` | tarea x dia | Solo si el Excel trae el detalle de tareas. Si no, no se inventan |

**`cl_user_weeks`:**

| Columna | Regla |
|---|---|
| `user_id` | Resuelto por email |
| `first_day`, `last_day` | date, **tal cual vienen en el Excel**. Entre 1 y 7 dias: `0 <= (last_day - first_day).days <= 6` |
| `closed` | `true` |
| `closed_date` | timestamptz, **la fecha de cierre del Excel**. Si trae solo fecha sin hora, usar las 12:00 `America/Bogota`. Si falta en alguna semana, es una duda |
| `score` | El total semanal del Excel |

**Semanas desfasadas (lunes vs sabado).** Las semanas del historial pueden empezar en lunes en un periodo y en sabado en otro. No se realinean: cada semana se inserta con su `first_day`/`last_day` real. Al hacer el cambio de convencion:
- Puede quedar una semana de **transicion corta** (menos de 7 dias): es valida.
- Puede haber **dias que caen en dos semanas** (ej. una semana lunes-domingo seguida de una que empieza el sabado anterior): es un solapamiento y **aborta**. El agente debe detectarlo al normalizar y preguntar como resolverlo.
- Puede haber **huecos** entre semanas: significan "no se hizo seguimiento", que no es lo mismo que 0 puntos. No rellenarlos.

**`day_of_week`: dia ISO de la fecha real (1 = lunes ... 7 = domingo), no la posicion dentro de la semana.** Este es el punto donde el desfase hace mas daño. Una semana que empieza un sabado tiene su primer dia en `6`, no en `1`. La app reconstruye la fecha con `first_day` + `day_of_week`, asi que un valor mal calculado manda los puntos a otro dia (o a otro mes en analytics mensual). Segun como venga el dia en el Excel:
- **Fecha** -> `fecha.isoweekday()`.
- **Nombre del dia** (Lun, Mar, ... / Mon, Tue, ...) -> su numero ISO (Lun = 1 ... Dom = 7).
- **Posicion dentro de la semana** ("Dia 1", "Dia 2", ...) -> `(first_day + timedelta(days=pos - 1)).isoweekday()`. **No** usar la posicion directamente.
- Si no esta claro cual de los tres es, preguntar.

Validar que la fecha reconstruida de cada dia caiga dentro de `[first_day, last_day]`.

**`cl_week_category_day_score`:**

| Columna | Regla |
|---|---|
| `user_id`, `cl_week_id`, `category_id` | `cl_week_id` de la semana insertada (`INSERT ... RETURNING id`); categoria desde el nombre, en `cl_user_categories` |
| `day_of_week` | **Entero** 1..7 (ver arriba) |
| `score` | Puntos logrados, tal cual del Excel |
| `points_possible` | Puntos posibles, tal cual del Excel. Si el Excel no los trae, preguntar: es NOT NULL y analytics lo usa para el % de cumplimiento |

Unicidad: una fila por (semana, categoria, dia) (`uq_wcds_week_category_day`). Si el Excel trae dos filas para la misma combinacion, es una duda.

**`cl_week_tasks`** (solo si el Excel trae el detalle):

| Columna | Regla |
|---|---|
| `user_id`, `cl_week_id` | De la semana insertada |
| `name` | varchar(200), tal cual (sin mayusculas forzadas) |
| `day_of_week` | **Texto** `'1'`..`'7'` (aqui es texto; en la tabla de puntajes es entero), un solo dia por fila |
| `importance` | `HIGH` o `STANDARD` |
| `category_id` | Desde el nombre, en `cl_user_categories` |
| `status` | `COMPLETE` o `FAILED`. Nunca `PENDING`: una semana cerrada no tiene pendientes |
| `detail` | Opcional, max 2000 caracteres |
| `last_modified_date` | timestamptz NOT NULL **sin default en la base**: usar el mismo valor que `closed_date` |

**Validaciones (reportar como duda, no corregir):**
- `cl_user_weeks.score` == suma de `score` de sus filas de puntaje. En la app es una invariante: si en el Excel no cuadra, preguntar cual vale.
- `0 <= score <= points_possible` en cada fila.
- No insertar filas en `0/0` (sin puntos posibles): en la app solo existen combinaciones con al menos una tarea.

**Categorias de checklist:**
- `cl_user_categories(user_id, name, priority, status)`. El nombre es unico por usuario **sin distinguir mayusculas** (indice `lower(name)`, contando las `DISABLED`): crear `health` si existe `Health` falla.
- Una categoria historica que ya no se usa se crea (con aprobacion, via `NEW_CATALOG_ITEMS`) con `status = 'DISABLED'`: sus puntos siguen apareciendo en analytics, pero no aparece para trabajo nuevo. `priority`: la maxima actual del usuario + 1 (consultarla en ejecucion).
- Las FK compuestas `(user_id, category_id)` y `(user_id, cl_week_id)` hacen que la base rechace filas que mezclen usuarios.

## 7. Duplicados

Gastos y peso no tienen una clave natural unica, asi que reimportar un archivo **duplica todo** en silencio, y sin DELETE no se puede limpiar desde un script.

**El agente generador** detecta los repetidos **dentro del Excel** y los reporta como duda. Dos gastos legitimos iguales el mismo dia existen (dos pasajes de bus): no deduplicar en automatico.

**El script, al ejecutarse**, contrasta con la base:
- **Gastos y peso:** consulta `count(*)` del usuario en la tabla destino dentro del rango de fechas del import. Si hay registros en ese rango, aborta mostrando el solapamiento, salvo que se pase `--allow-overlap`. Con `--allow-overlap`, compara fila por fila y **omite** las que ya existen, con estas claves:
  - gastos: `(recorded_on, amount, name)`;
  - peso: `(recorded_on, weight_kg)`.

  Reporta cuantas omitio.
- **Checklists:** antes de insertar, busca semanas del usuario que se solapen con cada semana del import: `first_day <= nueva.last_day AND last_day >= nueva.first_day`. Si encuentra alguna, **aborta siempre**, sin opcion de saltarlo. Tambien valida que las semanas del import no se solapen entre si.

Estado al 2026-11-30:
- **Gastos:** 46 (2026-11-01 a 2026-11-24).
- **Pesajes:** 0.
- **Checklists:** semanas cerradas 2026-11-14 a 11-20 y 11-21 a 11-27, y una abierta desde 2026-11-28. El historial importado debe terminar **antes del 2026-11-14**.

## 8. Que revisa el ejecutor antes de correrlo

Para que el agente generador sepa que se va a revisar (y lo deje facil de ver):
- que la conexion use la plantilla de la seccion 9, sin credenciales en el archivo;
- que no haya `DELETE`, `UPDATE` sobre registros existentes, `DROP` ni `TRUNCATE`;
- que sin `--commit` termine en `ROLLBACK`;
- que los mapeos y `NEW_CATALOG_ITEMS` coincidan con lo que el usuario aprobo;
- que los totales del resumen cuadren con el Excel;
- en checklists: `day_of_week` ISO derivado de la fecha real (no de la posicion), semanas sin solapes y datos insertados tal cual, sin recalculos.

## 9. Plantilla de conexion y esqueleto

```python
"""Import de <entidad> desde <archivo.xlsx> para rddc0321@gmail.com.
Uso: python import_x.py            (dry-run, rollback)
     python import_x.py --commit   (escribe)
"""
import argparse
import re
import sys
from datetime import date
from decimal import Decimal
from pathlib import Path

import psycopg2

ENV = Path(r"C:\Users\AsusTUF\Documents\Code\unified-lm\local\neon.env")
EMAIL = "rddc0321@gmail.com"

CATEGORY_MAP = {}          # valor Excel -> nombre de catalogo (si aplica)
NEW_CATALOG_ITEMS = []     # solo lo aprobado por el usuario
ROWS = [
    # (recorded_on, name, amount, category, payment_method, note, tags, src)
    # (date(2026, 1, 5), "MERCADO", Decimal("152300.00"), "Groceries", "Cash", None, [], "Hoja1!3"),
]


def connect():
    url = next(
        l.split("=", 1)[1].strip().strip("\"'")
        for l in ENV.read_text(encoding="utf-8-sig").splitlines()
        if l.startswith("NEON_DATABASE_URL=")
    )
    return psycopg2.connect(re.sub(r"^postgresql\+psycopg2://", "postgresql://", url), connect_timeout=10)


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--commit", action="store_true")
    parser.add_argument("--allow-overlap", action="store_true")
    args = parser.parse_args()

    conn = connect()
    try:
        cur = conn.cursor()
        cur.execute("SELECT id FROM users WHERE email = %s", (EMAIL,))
        # 1. resolver user_id y catalogos por nombre (lower(name)); juntar errores
        # 2. revisar solapamiento con la base
        # 3. si hay errores: imprimirlos, rollback, return 1
        # 4. crear NEW_CATALOG_ITEMS e insertar ROWS
        # 5. imprimir resumen
        if args.commit:
            conn.commit(); print("COMMIT")
        else:
            conn.rollback(); print("DRY-RUN: ROLLBACK")
        return 0
    except Exception:
        conn.rollback()
        raise
    finally:
        conn.close()


if __name__ == "__main__":
    sys.exit(main())
```
