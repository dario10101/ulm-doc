# ULM - Blog multiusuario

Estado: fases 1-3 implementadas (backend, lectura publica, UI de gestion). Falta la prueba manual en el navegador de la UI de gestion y la fase 4 (endurecimiento). Extension de links: [PLAN-BLOG-LINKS.md](../../plans/done/PLAN-BLOG-LINKS.md).

## Resumen

- Blog publico por usuario en `/blog/<username>`; `/blog` sin usuario describe la app. Ver un blog no requiere sesion.
- Menu superior con las secciones habilitadas, **maximo 6 a la vez** (`BLOG_MAX_ENABLED_SECTIONS`, B13); colapsa a desplegable en pantallas chicas.
- **Tipos de seccion** (catalogo extensible, B9): `home`, `about`, `professional` (una por usuario, contenido por **formulario**, B10) y `collection` (N por usuario: subsecciones + elementos `.md` que se suben y descargan; sin edicion en linea).
- Gestion en `/admin/blog` (resumen) y `/admin/blog/sections/:id` (editor por seccion). Permiso `blog`; quitarlo oculta el blog (404) sin borrar datos (B2).
- Imagenes solo por URL `https` (B14).

## Como esta implementado

### Username (cuenta, no blog)

- `users.username`: creado por el usuario (`PUT /me/username`, sin permiso `blog`), **inmutable** (B6, B8), unico sin distinguir mayusculas (indice sobre `lower(username)`), 3-30 caracteres `^[a-z0-9]+(?:-[a-z0-9]+)*$`, solo ASCII (evita homoglifos), lista de reservados solo en el backend (`app/services/username.py`; espejo de formato en `ulm-web/src/lib/username.ts`).
- La consulta previa da el 409 claro; la garantia real es el indice unico (TOCTOU).

### Contenido en base de datos (B0)

GitHub obligaba a OAuth/webhooks por usuario; el disco de Cloud Run es efimero. Un `.md` pesa KB: cabe en Neon, va con el backup y el borrado es transaccional. `ulm-repository` dejo de ser la fuente del blog.

### Tabla generica pk/sk (B11)

Decidido por el usuario contra mi recomendacion: **single-table design estilo DynamoDB** en Postgres, para que una migracion futura sea casi mecanica.

```
blg_entities: pk, sk, user_id (FK users), entity_type, gsi1pk, gsi1sk, data JSONB, version, created_at, updated_at
PRIMARY KEY (pk, sk) · UNIQUE (gsi1pk, gsi1sk) · CHECK (pk = 'USER#' || user_id) · CHECK entity_type
```

| Entidad | `sk` | `gsi1` (unicidad de slug) |
|---|---|---|
| Config | `BLOG` | — |
| Seccion | `SEC#<id>` (singletons usan el tipo: `SEC#home`) | `USER#<uid>#SECSLUG` / slug |
| Subseccion | `GRP#<sectionId>#<groupId>` | — |
| Elemento (metadatos) | `ITM#<sectionId>#<itemId>` | `USER#<uid>#SEC#<sectionId>#ITMSLUG` / slug |
| Cuerpo del `.md` | `BODY#<itemId>` (aparte: los listados no lo leen; tope de 400 KB por item en Dynamo) | — |

- **Aislamiento**: `user_id` es columna real con FK y el `CHECK` impide que un pk apunte a otro usuario; el repository arma el pk desde la sesion, nunca desde el cliente.
- **Sin FKs entre entidades**: la integridad la hace el service (borrar seccion borra subsecciones, elementos y cuerpos en la misma transaccion; borrar subseccion deja sus elementos sueltos). Tests de cada caso.
- **`data` validado con Pydantic al escribir y al leer**; cada contenido lleva `schema_version` (cambios de esquema se resuelven al leer, sin migracion). Un tipo desconocido se omite en la lectura (sigue contando para los topes).
- **Patrones de acceso por clave** (`LIKE 'prefijo%'` = `begins_with`): blog+secciones en una consulta, listado sin cuerpos, elemento por slug via gsi1, cuerpo por clave. **Regla**: una consulta nueva fuera de esos patrones se documenta antes de implementarla, para no perder la propiedad de migrable.
- **Bloqueo optimista** con `version_id_col` de SQLAlchemy (`WHERE version = <leida>`, 409 si cambio). Los cambios que afectan al conteo reescriben el registro `BLOG`, que hace de candado del tope N (equivale a *conditional write*).
- Ids **ULID** propios (`app/core/ids.py`): ordenables y sin secuencias.
- `app/repositories/blog_keys.py` es el unico lugar que conoce el formato de las claves; el repository es llave-valor generico (la interfaz de Dynamo) y los patrones viven en el service.
- Migracion a Dynamo: mismas claves; la unicidad de slugs pasa a un registro "candado" en `TransactWriteItems` (unico punto que no migra 1:1).

### Extensibilidad de tipos

Agregar un tipo = 1 modelo Pydantic + 1 entrada en `SECTION_TYPES` (`app/services/blog_section_types.py`) + vista y formulario Vue + entradas en `config/blogSectionTypes.ts` (publico) y `config/blogSectionEditors.ts` (admin). Sin migracion ni rutas nuevas; un test parametrizado por tipo lo cubre.

### URLs

- Rutas dinamicas por slug (B12): `/blog/:username/:section/:item`. Slug de seccion por defecto = nombre base de la plantilla; renombrar el boton no cambia el slug. Slug de elemento unico por seccion.
- La URL del elemento no depende de la subseccion (B15): moverlo no rompe links.

### API

- Privada `/blog/*` (permiso `blog`): settings, secciones (crear deshabilitada, habilitar con tope -> 422, singleton repetido -> 409), orden **atomico** con la lista completa (`PUT .../order`, tambien para subsecciones y elementos), contenido de plantilla, subsecciones, elementos `.md` (multipart; nuevo en borrador; slug existente -> 409 salvo `replace=true`, que conserva id, estado y posicion), descarga del original. Todo recurso ajeno responde 404.
- Publica `/public/blogs/{username}[/{section}/items[/{item}]]`: blog + secciones habilitadas con su contenido **en un request** (sin cascada); colecciones con elementos anidados en su subseccion (sin exponer ids) y sin cuerpo; elemento con cuerpo sin frontmatter.
- **404 uniforme** para todo lo que no se puede ver. Esquemas publicos separados de los privados (nunca email, ids internos ni avatar).
- **Cache solo en 200**: `Cache-Control: public, max-age=60, stale-while-revalidate=86400` + `ETag` (sha256) con 304 (`app/api/http_cache.py`). Los cambios tardan hasta 60 s en verse en publico.
- Topes contra abuso: 20 secciones, 20 subsecciones y 200 elementos por coleccion, `.md` ≤ 200 KB. `.md` UTF-8 con frontmatter cargado con `yaml.safe_load` (no cambiarlo). Se guarda **completo**: la descarga es identica a lo subido.

### Seguridad del render (XSS almacenado)

El blog corre en el mismo origen que la app privada. `lib/markdown.ts`: markdown-it sin HTML + links solo http(s)/mailto/`#`/rutas propias + imagenes solo https + DOMPurify, tambien en los campos markdown de las plantillas. Detalle: con `ALLOWED_URI_REGEXP` propio, DOMPurify valida **todos** los atributos no seguros contra el, asi que la expresion acepta valores sin `:` ni `/` (`_blank`, `lazy`).

### UI de gestion

- Resumen + editor por seccion (cada uno con URL), flechas subir/bajar (sin drag & drop), vista previa en campos markdown.
- La cabecera del editor manda **solo lo que cambio** (habilitar puede chocar con el tope y no debe bloquear un renombre). Formularios limpian con `nullIfBlank`; los 422 del backend se muestran tal cual.
- Subida en serie con resultado por archivo; un 409 ofrece "Replace it". Descarga con `<a href download>` (mismo origen, cookie incluida). Aviso de cambios sin guardar.

### Datos de prueba

`ulm-core/scripts/seed_blog.py`: script idempotente (no migracion, B16), pasa por `BlogAdminService` y corre en CI (`test_seed_blog.py`). Sin `--reset` no toca usuarios que ya tienen blog. Cubre todos los tipos, borradores, seccion deshabilitada y el tope de 6 (B17).

## Siguientes pasos

1. **Prueba manual en el navegador** de la UI de gestion.
2. **Fase 4, endurecimiento** (T9): CSP sin `unsafe-inline` (`img-src 'self' https:`), *rate limit* por IP en lo publico, cache de Cloudflare con purga al publicar, `Server-Timing` y medir carga en frio/caliente (cold start de Cloud Run + Neon dormido ≈ 2-4 s la primera visita).
3. Decision pendiente P2: slug de seccion viejo al cambiarlo (hoy sin redireccion, con aviso en la UI; despues, historial y redireccion).
4. Despues: imagenes propias ([PLAN-IMAGES.md](../../plans/PLAN-IMAGES.md)), editor de `.md` en linea, sync con GitHub, RSS, sitemap, SSR/prerender (SEO), blogs en otro subdominio para separar origen, login con contraseña (identidad `password` en `user_identities`, login por username o email), nuevos tipos de seccion.
