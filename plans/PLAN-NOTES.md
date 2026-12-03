# ULM - Plan del panel de notas privadas y repaso

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; decisiones abiertas en la seccion 6)
Panel para leer y repasar mis propios `.md` de notas, organizados por categorias, **visibles solo para su dueño**. Reemplaza el mock "Study & review" (`LearningPage.vue`, F3 en la wish-list). Es la pieza de ULM de [PLAN-STUDY.md](./PLAN-STUDY.md).

---

## 1. Punto de partida

| Pieza | Donde | Implicancia |
|---|---|---|
| Blog | `blg_entities` (pk/sk JSONB), subida de `.md`, colecciones | Hay pipeline de subida y render; pero el blog es **publico por diseño** |
| Render seguro | `MarkdownContent.vue` + `lib/markdown.ts` (DOMPurify) | Se reusa tal cual |
| Mock | `ulm-web/src/views/admin/LearningPage.vue`, item "Study & review" en `nav.ts` | Se reemplaza |
| Fuente de las notas | Repo `knowledge/` en git ([PLAN-STUDY.md](./PLAN-STUDY.md) seccion 7) | ULM es **espejo de lectura**, no editor (principio "un solo escritor") |
| Auth para scripts | PAT de [PLAN-MCP.md](./PLAN-MCP.md) fase 1 | El sync lo usa |

---

## 2. Donde guardar las notas: opciones

| Opcion | Como | Pro | Contra |
|---|---|---|---|
| A. Reusar el blog | Nuevo tipo de seccion `private_collection` en `blg_entities` | Reusa subida, orden, admin | Mezcla privado con un modulo cuya ruta publica existe: un bug de filtro expone notas. El blog no tiene busqueda ni tarjetas. Cuesta mas aislar que separar |
| **B. Modulo propio `nts_`** (recomendada) | Tablas relacionales: notas por `path`, categorias derivadas de carpetas, tarjetas | Sin ruta publica: privado por construccion. Busqueda full-text de Postgres. Tarjetas y FSRS naturales en SQL | Un modulo mas (back + front) |
| C. Leer de GitHub en vivo | ULM lee el repo con un token | Sin copia | Ya descartado para el blog (B0: OAuth/webhooks, disco efimero); latencia; sin busqueda |

Recomiendo **B**. Se reusan componentes del front (render, arbol), no el almacenamiento.

---

## 3. Diseño (opcion B)

### Datos (prefijo `nts_`)

- `nts_user_notes`: `id`, `user_id`, `path` (unico por usuario, p. ej. `kb/security/network-segmentation.md`), `title`, `area` (categoria = primera carpeta bajo `kb/`, o `area` del frontmatter), `tags` (array), `depth`, `frontmatter` JSONB (resto, sin interpretar), `body` (markdown), `content_hash` (sha256), `search` (`tsvector` generado, indice GIN), `updated_at` (del frontmatter), `synced_at`, `status` (`active`/`archived`).
- `nts_user_cards` (fase 3): `id`, `user_id`, `note_id`, `card_key` (hash de la pregunta: estable entre syncs mientras la pregunta no cambie), `question`, `answer`, estado FSRS (`stability`, `difficulty`, `due_at`, `reps`, `lapses`, `last_review_at`), `status`.
- `nts_user_reviews` (fase 3): `card_id`, `rating` (1-4), `reviewed_at`, `elapsed_days`. Historial necesario para recalibrar FSRS.

Concepto: **`tsvector` + indice GIN** = busqueda full-text nativa de Postgres (stemming, ranking) sin Elasticsearch. Suficiente para cientos/miles de notas.

### Sync git -> ULM (una via)

- Endpoint `PUT /notes/sync` (PAT con scope `write`, permiso `notes`): recibe un manifiesto `[{path, content_hash}]` y responde que paths necesita; luego `POST /notes/batch` con el contenido de esos. Paths que ya no estan -> `archived` (no se borran: las tarjetas conservan su historial).
- Cliente: script `knowledge/scripts/sync_ulm.py` (o comando `/sync` de Claude Code), invocable a mano o con un *git hook* `post-commit`.
- Parseo en el backend (`notes_parser.py`): frontmatter YAML, titulo, seccion `## Review` -> tarjetas. Determinista, sin LLM.
- Fallback sin PAT (antes de que exista): subir uno o varios `.md` desde la UI (multipart), mismo parser.
- **ULM no edita notas.** Un boton "abrir en GitHub/editor" en su lugar. Si algun dia ULM pasa a ser la fuente (decision S3 de [PLAN-STUDY.md](./PLAN-STUDY.md)), se agrega edicion y se invierte el sync.

### Wikilinks e imagenes

- `[[nombre]]` se resuelve contra `path`/`title` del mismo usuario al renderizar; no resuelto -> texto plano marcado.
- Imagenes: fuera de v1 (dependen de [PLAN-IMAGES.md](./PLAN-IMAGES.md)).

### UI (`/admin/notes`, reemplaza "Study & review")

- **Explorar**: arbol por area/carpeta + filtro por tags y `depth` + busqueda. Lista con titulo, area, `depth`, fecha.
- **Leer**: nota renderizada, backlinks (notas que la enlazan), sus tarjetas.
- **Repasar** (fase 3): cola de tarjetas vencidas intercaladas entre areas; muestra la pregunta, "mostrar respuesta", calificar Again/Hard/Good/Easy; link a la nota. Atajos de teclado.
- **Modo aleatorio** (fase 2, sin tarjetas): "una nota al azar de un area" para releer con proposito; util antes de tener FSRS.
- Indicadores: tarjetas vencidas hoy, retencion de 30 dias, conceptos por `depth` (las metricas de [PLAN-STUDY.md](./PLAN-STUDY.md) seccion 9).

### Permisos y privacidad

- Permiso nuevo `notes` en `PRIVATE_ROUTERS`. Todo filtrado por `user_id` (test A/B como el resto).
- Sin endpoints publicos. Sin integracion con el blog en v1 (publicar una nota como post = idea futura, copia explicita, nunca la misma fila).
- Las notas pueden contener datos sensibles: no se envian a ningun LLM salvo accion explicita del usuario (fase 4).

### FSRS

- Libreria `fsrs` (Python, la implementacion de referencia). El calculo es codigo puro en el service; el front solo manda la calificacion.
- Parametros por defecto (retencion objetivo 0,9). Optimizar parametros con el historial cuando haya cientos de repasos (fuera de v1).

---

## 4. Fases

| # | Fase | Estado |
|---|---|---|
| 1 | Modulo `nts_`: tablas notas + parser + subida manual desde UI + explorar/leer/buscar; permiso `notes`; tests A/B | Pendiente |
| 2 | Sync git -> ULM con PAT (manifiesto + batch) + script cliente; archivado de paths borrados; modo aleatorio | Pendiente (depende de [PLAN-MCP.md](./PLAN-MCP.md) fase 1) |
| 3 | Tarjetas desde `## Review` + repaso FSRS + metricas; elimina el mock | Pendiente |
| 4 | Tools MCP (`search_notes`, `get_note`, `get_due_cards`, `record_card_review`); opcional: evaluacion LLM de respuestas abiertas con [PLAN-AI-CREDITS.md](./PLAN-AI-CREDITS.md) | Pendiente |

---

## 5. Riesgos

- **Sobreconstruir**: la fase 1 solo vale si ya hay KB con contenido ([PLAN-STUDY.md](./PLAN-STUDY.md) fase 0). Sin notas, es un panel vacio.
- `card_key` por hash de la pregunta: editar la pregunta crea una tarjeta nueva y pierde el historial. Aceptable; alternativa: id explicito en el `.md` (`<!-- id:abc -->`), mas ruido en la nota.
- Notas grandes o muchas: el sync por manifiesto evita reenviar todo.

---

## 6. Decisiones abiertas

| id | Tema | Recomendacion |
|---|---|---|
| N1 | Opcion de almacenamiento (seccion 2) | B, modulo propio |
| N2 | Nombre del permiso/modulo | `notes` (las notas sirven tambien fuera del estudio) |
| N3 | Categoria = carpeta o frontmatter `area` | Carpeta por defecto, frontmatter la sobreescribe |
| N4 | Identidad de tarjetas | Hash de la pregunta (N4 se revisa si se pierden historiales seguido) |
| N5 | Subir solo `kb/` o todo el repo | Solo `kb/` y `reference/`; `topics/` y `practice/` son de trabajo del agente |
