# ULM - Plan de links personalizados del blog

Ultima actualizacion: 2026-12-14 (**fases 1-5 hechas y commiteadas**; falta la verificacion manual en el navegador)
Extension del modulo blog ([PLAN-BLOG.md](../technical/functionalities/PLAN-BLOG.md)): catalogo de links del usuario (redes, contacto, ventas), ubicados por seccion en medio de la pagina y en el pie, mas ajustes de UI del admin y del sitio publico.

---

## 1. Veredicto

Viable. Nada es una mala practica de fondo, pero hay **7 puntos a decidir** (seccion 2), porque cambian el modelo de datos o contradicen otro requisito. El resto (seccion 3) son riesgos que resuelvo con un default razonable, salvo que digas otra cosa.

---

## 2. Bloqueantes (necesito tu decision)

### P1. ¿El pie de pagina se configura por seccion o una sola vez para todo el blog?

Pides que cada seccion elija sus links "al final". El pie es parte del layout (es el mismo en todas las paginas). Configurarlo por seccion implica:
- **Pie inconsistente**: el visitante ve iconos distintos al cambiar de pestaña del menu. Es raro en un sitio web; lo normal es un pie fijo.
- **Paginas de un `.md`** (`/blog/u/escritos/mi-post`): heredarian el pie de su seccion. Funciona, pero es otra regla que mantener.
- **Configuracion repetida**: con 6 secciones, configurar el mismo pie 6 veces.

**Recomendacion**: pie **global**, configurado en `/admin/blog` (mismo bloque de links: orden y habilitar/deshabilitar). Los links **en medio** si por seccion, porque ahi cada plantilla tiene sentido propio.

### P2. ¿Que pasa con los links que ya existen en las plantillas?

Hoy hay dos mecanismos parecidos:
- `links[]` en **Sobre mi** y **Perfil profesional** (bloque "Enlaces", label + URL https).
- `cta` en **Inicio** (el boton "Escríbeme": un solo boton con texto + URL).

Si se suma el sistema nuevo sin tocar estos, quedan **dos formas de hacer lo mismo** en el mismo formulario: el usuario no sabe cual usar y el codigo mantiene ambas.

**Recomendacion**:
- **Eliminar `links[]`** de Sobre mi y Perfil profesional. Sus datos se migran a la lista global con una mejora en lectura (*upgrade-on-read*, `schema_version` 1 -> 2, que el plan del blog ya preve) y quedan habilitados en medio de esa seccion. Asi nada se pierde.
- **Mantener `cta`**: es una llamada a la accion con estilo de boton principal, no un link de perfil. Los links en medio de Inicio van debajo del `cta`.

### P3. "Si no hay nombre, se muestra el link crudo" contradice la ofuscacion

Para **Email** y **WhatsApp**, mostrar el link crudo pone el correo o el telefono en texto visible: la ofuscacion queda inutil.

**Recomendacion**: sin nombre, Email y WhatsApp muestran el **nombre del tipo** ("Email", "WhatsApp"); el resto, el link crudo como pediste (sin `https://` y sin `www.`, para que sea legible).

### P4. Secciones contraidas por defecto en cada visita

Contraer **todo** al entrar al editor de una seccion obliga a un clic extra cada vez, incluido en "Content", que es la razon principal de entrar.

**Recomendacion**: contraidas por defecto la primera vez y **recordar el estado por navegador** (`localStorage`, como el tema). Si prefieres que siempre arranquen contraidas, tambien se puede; dime cual.

En ambos casos aplico:
- **Contraer no descarta cambios**: el contenido se oculta con `v-show` (sigue montado), asi los cambios sin guardar no se pierden.
- **Error al guardar -> se abre la seccion** que tiene el campo con error, para que no quede oculto.

### P5. ¿Un link nuevo aparece solo en las secciones, o hay que activarlo en cada una?

**Recomendacion**: *opt-in*. Un link nuevo de la lista global **no se muestra** en ninguna seccion hasta habilitarlo ahi. Evita publicar por accidente un correo o telefono recien agregado.

### P6. Iconos de marca

`lucide` (la libreria de iconos del proyecto, v1.45) **ya no trae iconos de marcas**: no hay GitHub, LinkedIn, Instagram, etc. Para el pie (solo icono) son imprescindibles.

**Recomendacion**: `simple-icons` (paquete con SVG de marcas, licencia CC0, se importa solo lo usado). Hay que verificar al implementar que esten todas las marcas: algunas (LinkedIn entre ellas, si no recuerdo mal) se retiraron del paquete a pedido de la marca. Para las que falten, un icono generico de lucide (`Globe`, `ShoppingBag`, `Mail`). Alternativa: SVG propios dibujados a mano (mas trabajo, mismo resultado).

### P7. ¿En que base van los datos de prueba?

"BD de pruebas" la interpreto como la **base local** (Docker), no la de produccion (Neon). Lo haria extendiendo `scripts/seed_blog.py` (re-ejecutable) para el usuario 1 (`ruben.d21pc@gmail.com`, username `rubendorado`). Si quieres datos en produccion, te dejo el comando para que lo ejecutes tu.

---

## 3. Riesgos que resuelvo con un default (avisame si no estas de acuerdo)

### 3.1 La ofuscacion es una barrera debil, y el punto debil no es el HTML

El blog es una SPA (*single-page application*: el HTML llega vacio y Vue lo pinta con JavaScript). Un bot que no ejecuta JS no ve nada del blog, ni siquiera el correo. El dato real viaja en el **JSON** de `GET /api/public/blogs/<usuario>`, que cualquier bot puede leer sin JS.

Por eso la ofuscacion va **en la respuesta de la API**, no solo en el front:
- El backend manda Email y WhatsApp **codificados** (por ejemplo, invertidos y en base64), sin `mailto:` ni `wa.me` legibles.
- El front los decodifica **al hacer clic** y abre el link. Hasta ese momento, el `href` no existe en la pagina.

Frena bots genericos que buscan patrones de correo. No frena a alguien que mire el codigo de ULM. Efecto secundario: esos dos son `<button>`, no `<a>`, asi que no se puede "copiar enlace" ni abrir con clic central.

### 3.2 Los links deshabilitados no deben salir de la base

Si la API publica mandara toda la lista y el front filtrara las deshabilitadas, un correo deshabilitado seguiria publicado en el JSON. **La API publica resuelve en el backend** y devuelve solo los links habilitados de cada ubicacion.

### 3.3 Validar en front y back sin duplicar reglas

Validar los mismos dominios en Python y en TypeScript por separado termina con reglas distintas en cada lado (*drift*). El **catalogo de tipos** (nombre, dominios permitidos, maximo por tipo, si se ofusca) vive en el backend y se envia al admin en `GET /blog/settings`, igual que hoy `section_types`. El front valida con esos datos para dar respuesta inmediata; el backend es la autoridad final. Tests en ambos lados.

### 3.4 "Links diferentes" dentro de un tipo

Se comparan **normalizados**: dominio en minusculas, sin `www.`, sin `/` final, sin `?utm_...`. Asi `https://www.github.com/Ruben/` y `https://github.com/ruben` cuentan como el mismo. Entre tipos distintos no se compara (un "Sitio web" puede apuntar a un GitHub).

### 3.5 Borrar un link usado en secciones

Al borrarlo de la lista global, desaparece de todas las ubicaciones (se limpia al guardar y se ignora al leer si quedo una referencia huerfana). El admin avisa: "Se quitara de N secciones".

### 3.6 Acortadores de las propias marcas

Se aceptan los acortadores **oficiales** (`amzn.to`, `a.co`, `meli.la`, `etsy.me`, `youtu.be`), porque las plataformas los generan solas (sobre todo para afiliados). No se aceptan acortadores genericos (`bit.ly`): ocultan el destino y permiten etiquetar como "GitHub" un sitio de *phishing*.

---

## 4. Catalogo de tipos (propuesta)

Agrupado para el selector; el usuario ordena luego como quiera. Maximo **5 por tipo** (hasta 90 links en total, una cifra acotada).

| Grupo | Tipo | Que pide | Validacion (dominios, incluye subdominios donde se indica) |
|---|---|---|---|
| General | Sitio web personal | URL | cualquier `https://` |
| Contacto | Email ⚠️ | correo | formato de email; se guarda como `mailto:` **sin parametros** (`?bcc=`, `?body=` prohibidos) |
| Contacto | WhatsApp ⚠️ | telefono con codigo de pais | solo digitos (8-15, formato E.164 sin `+`); se arma `https://wa.me/<digitos>`. Tambien acepta pegar un link `wa.me/...` |
| Profesional | LinkedIn | URL | `linkedin.com` y subdominios de pais (`co.linkedin.com`) |
| Profesional | GitHub | URL | `github.com` |
| Profesional | GitLab | URL | `gitlab.com` |
| Profesional | Kaggle | URL | `kaggle.com` |
| Redes | X / Twitter | URL | `x.com`, `twitter.com` |
| Redes | Instagram | URL | `instagram.com` |
| Redes | Facebook | URL | `facebook.com`, `m.facebook.com`, `fb.com` |
| Redes | TikTok | URL | `tiktok.com` |
| Redes | YouTube | URL | `youtube.com`, `m.youtube.com`, `youtu.be` |
| Ventas | Mercado Libre | URL | `mercadolibre.com.{ar,bo,cl,co,cr,do,ec,gt,hn,mx,ni,pa,pe,py,sv,uy,ve}`, `mercadolivre.com.br` (y subdominios como `articulo.` o `perfil.`), `meli.la` |
| Ventas | Amazon | URL | `amazon.{com,com.mx,com.br,ca,es,co.uk,de,fr,it}`, `amzn.to`, `a.co` |
| Ventas | Etsy | URL | `etsy.com`, `etsy.me` |
| Ventas | Udemy | URL | `udemy.com` |
| Apoyo | Buy Me a Coffee | URL | `buymeacoffee.com` |
| Apoyo | Patreon | URL | `patreon.com` |

⚠️ = el formulario muestra el aviso de exposicion: "Será visible para cualquiera que visite tu blog. Usa un correo o número secundario si no quieres recibir spam".

Todos los tipos con URL: solo `https://`, sin usuario ni contraseña en la URL (`https://user:pass@...`) y con largo maximo de 500.

---

## 5. Diseño propuesto

### 5.1 Datos (tabla `blg_entities`, sin migracion de esquema)

| Entidad | sk | data |
|---|---|---|
| Blog (existente) | `BLOG` | **implementado**: `links: [{id: ULID, type, url, label?}]` dentro del registro BLOG (no una fila `LINKS` nueva: el CHECK de `entity_type` habria exigido migracion, y la lectura publica ya lee BLOG). Su `version` evita que dos pestañas se pisen |
| Seccion (existente) | `SEC#<id>` | `links: {inline: [{id, enabled}], end: [{id, enabled}]}` **fuera** de `content`, porque no depende de la plantilla |

Son pocos links (≤90), siempre se leen juntos. `home` sube a `schema_version` 2: el upgrade descarta `cta` (L2).

### 5.2 API

| Metodo | Ruta | Que hace |
|---|---|---|
| `GET/POST` | `/blog/links` | lista del usuario / alta (422 con el motivo si no valida) |
| `PUT/DELETE` | `/blog/links/{id}` | editar / borrar (lo quita de las secciones) |
| `PUT` | `/blog/sections/{id}/links` | orden + habilitados en medio (`inline`) y al final (`end`) de la seccion |
| `GET` | `/public/blogs/{username}` | agrega los links ya resueltos: solo los habilitados, Email/WhatsApp codificados |

### 5.3 Ubicacion "en medio" por plantilla

| Plantilla | Donde |
|---|---|
| Inicio | debajo de la introduccion (el `cta` "Escríbeme" se elimino, L2) |
| Sobre mi | despues de la biografia (los `links[]` y certificaciones propios se mantienen) |
| Perfil profesional | debajo del resumen, antes de la experiencia |
| Coleccion | debajo de la introduccion |

Diseño: agrupados por categoria con su titulo, separados por una linea vertical del color del texto. En medio: icono + nombre, sin borde (solo fondo al pasar el mouse), en fila que se parte en varias lineas. Al final: solo iconos, centrados, con `aria-label` y `title` con el nombre (sin texto visible, un lector de pantalla necesita el nombre). Iconos en el color de la marca; las marcas negras (o casi) usan el color del texto para verse en tema oscuro.

### 5.4 UI

- **Componente `CollapsibleCard`** (`BaseCard` + encabezado con boton `aria-expanded`), usado en todos los bloques de `/admin/blog` y del editor de seccion. Las secciones nuevas que se agreguen usan el mismo componente.
- `/admin/blog`: bloque nuevo **Links** (agregar con selector de tipo, editar, borrar).
- Editor de seccion: bloque nuevo **Links** con dos ubicaciones, "en medio" y "al final" de la plantilla, cada una con la lista de links globales: checkbox de habilitar + flechas de orden dentro de la categoria (`MoveButtons`). Opt-in: un link nuevo llega deshabilitado.
- Sitio publico: encabezado **fijo** (`sticky top-0`, fondo opaco y `z-index`, en todos los templates). Pie global mas compacto y sin links (los "al final" son parte de la plantilla, antes del pie).

---

## 6. Fases

| Fase | Contenido | Estado |
|---|---|---|
| 1. UI sin datos nuevos | `CollapsibleCard` + `useCollapsed` en `/admin/blog` y editor; encabezado fijo; pie compacto | ✅ |
| 2. Backend | `app/services/blog_links.py` (catalogo, validacion por tipo, ofuscacion), links en BLOG, ubicaciones por seccion, endpoints, resolucion publica, `cta` fuera (home v2) | ✅ |
| 3. Admin | `LinksPanel` en `/admin/blog`, `SectionLinksPanel` en el editor, avisos de exposicion, validacion inmediata | ✅ |
| 4. Publico | `BlogLinkList` (en medio por plantilla, al final en `BlogSectionPage`), `LinkTypeIcon` con `simple-icons` | ✅ |
| 5. Datos de prueba | `seed_blog.py`: 19 links (uno por tipo, dos correos) para `rubendorado`; modo `--links` que no borra nada | ✅ |

Verificacion 2026-11-16: `pytest` 638 verde, `ruff` limpio; `vitest` 371 verde, `vue-tsc`, `eslint` y `vite build` OK. Base local cargada con `python -m scripts.seed_blog --links` (no se uso `--reset`: el blog local tenia cambios manuales). ⏳ Falta la verificacion manual en el navegador.

Iconos (L7): `simple-icons` 16 no trae LinkedIn, Mercado Libre ni Amazon; usan `Briefcase`, `ShoppingBag` y `ShoppingCart` de lucide.

---

## 7. Decisiones

Estas decisiones mandan sobre las propuestas de las secciones 2-5 cuando difieren.

| # | Decision | Fecha |
|---|---|---|
| L1 | El pie global queda igual (solo mas compacto, sin links). Los links "al final" son **parte de la plantilla de cada seccion** (al final de su contenido, antes del pie): dos ubicaciones por seccion, `inline` (en medio, icono + nombre) y `end` (al final, solo icono) | 2026-11-16 |
| L2 | Los `links[]`/certificaciones de **Perfil profesional** y los `links[]` de **Sobre mi** quedan como estan. El `cta` de **Inicio** se elimina (`schema_version` 2 lo descarta al leer); "Escríbeme" pasa a ser un link del sistema nuevo | 2026-11-16 |
| L3 | Los links se **agrupan por categoria** (Contacto, Profesional, Redes sociales, Tienda, Apoya mi trabajo, Web), en orden fijo; dentro de cada una, el orden del usuario. Una categoria sin links habilitados no se muestra. Aplica en medio y al final | 2026-11-16 |
| L4 | Sin nombre personalizado, cada link muestra el nombre del sitio ("LinkedIn", "Email"...); nunca el link crudo. **Sitio web** exige nombre (puede ser la misma URL) | 2026-11-16 |
| L5 | Bloques colapsables: contraidos la primera vez; el estado se recuerda por navegador (`localStorage`) | 2026-11-16 |
| L6 | Links nuevos *opt-in*: no aparecen en ninguna seccion hasta habilitarlos ahi | 2026-11-16 |
| L7 | Iconos: `simple-icons`; las marcas que falten usan un icono generico de lucide | 2026-11-16 |
| L8 | Datos de prueba en la base local (Docker) via `seed_blog.py`. Los riesgos de la seccion 3 se aplican como estan | 2026-11-16 |
