# ULM - Plan de imagenes propias

Ultima actualizacion: 2026-12-02 (**propuesta, sin empezar**; falta elegir la opcion y resolver las decisiones de la seccion 5)
Alojar nosotros las imagenes del blog (y despues de otros modulos) en vez de depender de URLs externas (B14 en [PLAN-BLOG.md](../technical/functionalities/PLAN-BLOG.md)).

---

## 1. Problema

Hoy toda imagen del blog es una URL `https` externa (`cover_url` del `.md`, `![]()` en el cuerpo, `image_url` de los highlights, `photo_url` de about). Eso trae:

- **Rastreo de visitantes**: el navegador de quien visita pide la imagen al servidor de origen, que ve IP, hora, User-Agent y sus propias cookies. Un usuario malintencionado puede poner una imagen de su servidor y registrar a todos los que visitan su blog.
- **Links rotos**: si el origen borra o mueve la imagen, desaparece del blog sin aviso.
- **Hotlinking bloqueado**: muchos sitios (Instagram, Facebook) no dejan usar sus imagenes desde otro dominio.
- **Fricciones**: para poner una foto, el usuario tiene que subirla primero a otro servicio.

Objetivo: que el usuario **suba** la imagen desde el admin y el blog la sirva desde un dominio nuestro, rapido (CDN), sin datos de quien visita hacia terceros.

---

## 2. Opciones

Contexto que condiciona: front en Cloudflare Worker, API en Cloud Run (us-east1, 512Mi, min 0), Postgres en Neon (capa gratis, poco espacio), dominio en Cloudflare.

### A. Cloudflare R2 + dominio propio (`img.getulm.app`) — **recomendada**

Bucket R2 (almacenamiento de objetos con API compatible con S3), expuesto en un subdominio con la cache de Cloudflare delante.

| Ventajas | Desventajas |
|---|---|
| **Sin costo de egress** (salida de datos): servir imagenes no cuesta, que es el gasto que crece con las visitas | Un proveedor mas a configurar (token de API de R2, bucket, dominio) |
| Capa gratis generosa en almacenamiento y operaciones para el volumen de ULM | Las credenciales de R2 viven en Cloud Run (Secret Manager): otro secreto que rotar |
| Mismo proveedor que el dominio: el subdominio y la CDN se configuran en el mismo panel | Redimensionar al vuelo no viene incluido (hay que generar variantes al subir, o pagar Cloudflare Images) |
| API S3: `boto3` en el back, MinIO en local, sin atarse al proveedor | |
| Subdominio separado = **otro origen**: un archivo malicioso no corre con la sesion de `getulm.app` | |

### B. Google Cloud Storage (mismo proyecto que Cloud Run)

| Ventajas | Desventajas |
|---|---|
| Mismo proveedor que la API: autenticacion por la cuenta de servicio de Cloud Run, sin claves nuevas | **El egress se cobra** fuera de la capa gratis; un blog con trafico o un hotlink ajeno sube la factura |
| Ya esta previsto un bucket para backups (fase 8 de [PLAN-DEPLOY.md](../technical/functionalities/PLAN-DEPLOY.md)) | Para CDN y dominio propio hace falta un load balancer (costo fijo mensual) o poner Cloudflare delante igual |
| | La capa gratis solo aplica en ciertas regiones |

### C. En Postgres (columna `bytea` en Neon)

| Ventajas | Desventajas |
|---|---|
| Cero infraestructura nueva; transaccional con el resto de los datos | **Infla la base**: Neon gratis tiene poco espacio; unas cientos de fotos lo llenan |
| Backups incluidos en el `pg_dump` | Infla tambien cada backup y cada restore |
| | Cada imagen pasa por Cloud Run: arranques en frio, CPU y memoria gastados en servir bytes |
| | Sin CDN salvo configurar cache en el Worker; cada visita sin cache despierta la API y la base |
| | Mismo origen que la app si se sirve por `/api` (ver riesgo de archivos maliciosos, seccion 3) |

Solo tendria sentido para un puñado de imagenes muy chicas (avatares). Descartada como estrategia general.

### D. Proxy de imagenes (estilo *camo* de GitHub)

Se siguen usando URLs externas, pero el front las pide a `img.getulm.app/proxy?url=...&sig=...`; el back (o un Worker) la descarga y la sirve con cache.

| Ventajas | Desventajas |
|---|---|
| Elimina el rastreo: el origen solo ve nuestro servidor | **No resuelve los links rotos** ni el hotlinking bloqueado |
| No cambia la experiencia del usuario (sigue pegando URLs) | El usuario igual necesita alojar la imagen en otro lado |
| Se puede hacer en un Worker de Cloudflare, sin tocar Cloud Run | Riesgo de **SSRF** (que el proxy pida direcciones internas) y de **proxy abierto**: requiere firmar las URLs (HMAC) y bloquear IPs privadas |

Util como complemento (para las URLs externas que se mantengan), no como solucion.

### E. Servicio administrado (Cloudflare Images, Cloudinary, imgix)

| Ventajas | Desventajas |
|---|---|
| Redimensionado, formatos (WebP/AVIF) y CDN incluidos | Costo mensual fijo o por transformacion, aun con poco uso |
| Menos codigo propio de validacion y variantes | **Dependencia del proveedor**: URLs y API propias, migrar despues es caro |
| | Para un proyecto personal es pagar por algo que R2 + Pillow hace gratis |

### F. Hibrida: "importar al guardar"

Al guardar una URL externa, el back descarga la imagen y la copia a nuestro almacenamiento (A o B).

| Ventajas | Desventajas |
|---|---|
| El usuario sigue pegando URLs; el blog queda sin rastreo ni links rotos | Mismo riesgo de SSRF que D, y ademas en cada guardado |
| Migra lo existente sin trabajo manual | Puede copiar imagenes con derechos de autor sin que el usuario lo note |
| | Necesita la infraestructura de A o B igual: es una capa extra, no una alternativa |

Candidata a una fase posterior sobre A.

---

## 3. Propuesta: opcion A, subiendo por la API

```
admin (navegador) ──POST multipart──► Cloud Run ulm-core
                                        ├─ valida, re-codifica (Pillow), genera variantes
                                        ├─ PUT ──► R2 bucket ulm-media
                                        └─ INSERT metadatos ──► Neon
visitante ──GET──► img.getulm.app (cache de Cloudflare) ──► R2
```

**Por que por la API y no con URL prefirmada** (*presigned URL*: el navegador sube directo al bucket con un permiso temporal): con la prefirmada el archivo llega sin pasar por nuestras validaciones. Re-codificar en el back es lo que elimina los riesgos de abajo. A las imagenes de un blog personal (pocas, de pocos MB) les sobra el limite de peticion de Cloud Run.

**Reglas del archivo**

- Formatos de entrada: JPEG, PNG, WebP (y GIF estatico). Se detecta por los **bytes iniciales** (*magic bytes*), no por la extension ni el `Content-Type` que manda el navegador.
- **Nada de SVG**: es XML que puede llevar `<script>`; sanitizarlo bien es dificil.
- Tamaño maximo de subida (p. ej. 8 MB) y de pixeles (`Image.MAX_IMAGE_PIXELS`), contra las **bombas de descompresion** (un PNG chico que al abrirse ocupa GB de memoria).
- **Re-codificar siempre** con Pillow a WebP: quita los metadatos **EXIF** (incluida la ubicacion GPS de las fotos del celular) y descarta archivos *poliglota* (validos como imagen y como HTML o JS a la vez).
- Variantes fijas generadas al subir (p. ej. 400, 1200 y 2000 px de ancho) para `srcset`; nunca agrandar.

**Nombres y cache**

- Clave: `u/<user_id>/<uuid>-<ancho>.webp`. El nombre es **inmutable**: una imagen nueva es otra clave, asi se sirve con `Cache-Control: public, max-age=31536000, immutable` y nunca hay que invalidar la cache.
- El `uuid` no se puede adivinar, pero la imagen es **publica** para quien tenga la URL. Una imagen de un borrador no es secreta (como hoy con las URLs externas).

**Metadatos**

Tabla nueva generica (p. ej. `med_assets`: `id`, `user_id`, `module`, `width`, `height`, `bytes`, `created_at`, `deleted_at`). Es otra tabla, y no una entidad de `blg_entities`, porque la usaran otros modulos (English ya muestra imagenes) y porque `entity_type` tiene un CHECK que igual pediria una migracion.

**Como las referencia el contenido**

- En los campos de plantilla (`photo_url`, `image_url`, `cover_url`): un selector "Subir / Elegir de mis imagenes" que guarda la URL `https://img.getulm.app/...`. Sigue siendo una URL `https`, asi que **la validacion actual no cambia**.
- En el `.md`: el admin ofrece "copiar markdown" (`![alt](https://img.getulm.app/...)`). Opcion mas limpia, a decidir: un esquema propio `ulm-img:<id>` que el render resuelve; permite cambiar de dominio o de proveedor sin reescribir los `.md`.

**Borrado y huerfanos**

- Borrar una imagen usada rompe el contenido. Opciones: (1) avisar con "usada en ..." como los links (`used_in`), recorriendo los documentos del usuario; o (2) borrado logico y una tarea que borra del bucket lo que lleva N dias sin referencias.
- Al borrar un usuario, borrar su prefijo `u/<user_id>/`.

**Limites por usuario**: cuota de cantidad y de bytes en `config.py` (como `blog_max_*`), para que un usuario no llene el bucket.

**Local y tests**: MinIO en el `docker-compose` (API S3 compatible) y un adaptador `MediaStorage` con una implementacion en memoria para pytest. Nunca R2 real en tests.

**CSP**: con imagenes propias, el blog podria limitarse a `img-src 'self' https://img.getulm.app` si se eliminan las externas. Hoy la CSP no tiene `img-src` (T9 pendiente por los origenes de imagenes de English).

---

## 4. Riesgos

| Riesgo | Mitigacion |
|---|---|
| Subir contenido ilegal o abusivo (lo servimos nosotros) | Solo usuarios invitados (hoy el login esta en modo Testing); cuotas; poder borrar el prefijo de un usuario |
| Archivo malicioso que se ejecute en el navegador | Re-codificar, sin SVG, `Content-Type: image/webp` fijo, `X-Content-Type-Options: nosniff`, dominio separado |
| Memoria de Cloud Run (512Mi) al procesar fotos grandes | Limite de pixeles y de tamaño; procesar de a una; medir con una foto de 12 MP |
| Costo inesperado | R2 sin egress; alertas de uso en Cloudflare |
| Fuga de la clave de R2 | Token con permiso solo sobre el bucket `ulm-media`, en Secret Manager |

---

## 5. Decisiones pendientes

| # | Decision | Opciones | Recomendacion |
|---|---|---|---|
| I1 | Proveedor | A (R2) / B (GCS) / C (Postgres) / E (administrado) | **A** |
| I2 | URLs externas existentes | Mantenerlas permitidas / prohibirlas despues de migrar / pasarlas por proxy (D) | **Mantenerlas** en v1; decidir despues de usar las propias un tiempo |
| I3 | Referencia en el `.md` | URL completa / esquema `ulm-img:<id>` | **URL completa** en v1 (no toca el render ni la validacion) |
| I4 | Borrado de una imagen usada | Avisar con `used_in` / borrado logico + limpieza periodica | **Avisar** (mismo patron que los links) |
| I5 | Alcance | Solo blog / generico desde el principio | **Generico** (tabla y servicio sin `blog` en el nombre), UI solo en el blog |
| I6 | Cuotas | Cantidad y bytes por usuario | Proponer valores al implementar (p. ej. 200 imagenes / 200 MB) |

---

## 6. Fases (tentativas, sujetas a las decisiones)

| Fase | Contenido | Estado |
|---|---|---|
| 1 | Infra: bucket R2 `ulm-media`, dominio `img.getulm.app`, token y secreto en Cloud Run (`ulm-infra`); MinIO en local | ⏳ |
| 2 | Back: tabla `med_assets` + migracion, `MediaStorage` (R2 / memoria), validacion y re-codificacion con Pillow, endpoints subir / listar / borrar, cuotas, tests | ⏳ |
| 3 | Front: componente de subida con vista previa, galeria "mis imagenes", selector en los campos de imagen de las plantillas, "copiar markdown" | ⏳ |
| 4 | Render: `srcset` con las variantes en el blog publico | ⏳ |
| 5 (opcional) | Importar URLs externas al guardar (F) o proxy (D) para las que queden | ⏳ |
