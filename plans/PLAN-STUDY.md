# ULM - Plan de estudio y aprendizaje personalizado

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; recomendacion en la seccion 6, decisiones abiertas en la 11)
Estrategia global para aprender cualquier tema (cursos, libros, documentacion, proyectos) con un agente de IA como tutor, una Knowledge Base (KB) propia en `.md` y repaso espaciado. ULM es **una pieza** del sistema, no el sistema.

Relacionados: [PLAN-NOTES.md](./PLAN-NOTES.md) (panel de notas y repaso en ULM), [PLAN-MCP.md](./PLAN-MCP.md) (tools de conocimiento), [PLAN-ENGLISH-V2.md](./PLAN-ENGLISH-V2.md) (cruce con ingles), [PLAN-AI-CREDITS.md](./PLAN-AI-CREDITS.md) (costo de IA). Prompt actual del agente: `C:\Users\AsusTUF\Documents\Study\Study-guide\prompt.txt`.

---

## 1. Diagnostico de la estrategia actual

Estrategia: curso -> notas rapidas -> explicar oralmente lo aprendido a un agente -> el agente corrige, pregunta y consolida en `.md`.

**Por que funciona** (no es casualidad, son tecnicas con evidencia):

| Tecnica | Donde aparece hoy | Que es |
|---|---|---|
| *Generation effect* / Feynman | Explicar con tus palabras | Producir una explicacion fija mas que releerla y expone los huecos. |
| *Elaborative interrogation* | Preguntas del agente antes de responder | Preguntarse "por que" conecta el concepto con lo que ya sabes. |
| Feedback inmediato | Correcciones A-E del prompt | Corrige el error antes de que se consolide. |
| Conexion con conocimiento previo | Seccion 8 del prompt | Un concepto anclado a otro se recupera mejor. |

**Huecos (lo que limita el resultado a mediano plazo):**

1. **No hay repaso espaciado.** La recuperacion activa ocurre justo despues de la clase (seccion 7 del prompt), cuando el recuerdo esta fresco. Concepto: *curva del olvido* + *spacing effect*: lo que no se recupera a los dias/semanas se pierde, aunque se haya entendido bien. Es el hueco mas grande.
2. **La KB es de escritura, no de lectura.** Se documenta pero nada obliga a volver a ella. Una KB que no se consulta es un archivo muerto.
3. **El agente no tiene estado entre chats** salvo que lea los `.md`. Si la KB vive en archivos que el chat no ve (o se pegan a mano), cada sesion arranca de cero.
4. **Ilusion de competencia**: leer una buena explicacion de la IA se siente como entender. El prompt lo mitiga (preguntas antes de explicar), pero solo si el usuario no pide "explicamelo" de entrada.
5. **Practica opcional**: la seccion 10 la deja a criterio. Sin un minimo de practica, el nivel se queda en "comprension conceptual" y no llega a "aplicacion".
6. **Sin medida de progreso**: no se sabe que se retiene ni que tan rapido se avanza. El "% del curso" es una metrica de vanidad.
7. **Riesgo especifico tuyo**: eres desarrollador y tienes ULM. Es tentador **construir el sistema de estudio en vez de estudiar** (seccion 19 de tu prompt lo dice, aplicalo tambien a ULM). Por eso la fase 0 de este plan no tiene codigo.

---

## 2. Principios (la base de todas las opciones)

1. **Aprender > practicar > comprender > consolidar > documentar** (tu seccion 19, se mantiene).
2. **Recuperar, no releer**: todo repaso es una pregunta que respondes antes de ver la respuesta.
3. **Espaciar**: repasar en intervalos crecientes (1d, 3d, 1sem, 1mes...), calculados por un algoritmo, no a criterio. Concepto: **FSRS** (*Free Spaced Repetition Scheduler*), el algoritmo moderno de Anki; estima la probabilidad de recordar y agenda el repaso cuando cae a ~90%.
4. **Intercalar** (*interleaving*): mezclar temas en el repaso (ciberseguridad + AWS + SQL) en vez de bloques de un solo tema. Cuesta mas y retiene mas (*desirable difficulty*).
5. **Una fuente de verdad para el conocimiento**: los `.md`. El chat es efimero; la KB persiste.
6. **Un solo escritor por etapa**: o la KB vive en archivos (git) o en ULM, nunca editada en los dos a la vez. Sincronizacion bidireccional = conflictos.
7. **Practica minima obligatoria por modulo**, no por clase: un lab, script o diseño al cerrar cada modulo.
8. **Pocos temas activos**: maximo 2 en paralelo (uno principal, uno secundario). Ingles cuenta aparte.

---

## 3. El ciclo de aprendizaje propuesto

```
  [Antes]        [Durante]          [Despues]                    [Dias despues]      [Fin de modulo]
  Objetivo  ->   Curso/libro  ->    Explicacion oral       ->    Repaso espaciado -> Practica + prueba
  + pre-test     + notas rapidas    -> analisis del agente       (tarjetas FSRS,     de transferencia
                                    -> nota KB + tarjetas         intercalado)
```

| Paso | Que haces | Que hace el agente | Tiempo |
|---|---|---|---|
| **Antes** | Lees el objetivo del modulo (`topic.md`) | Hace 2-3 preguntas de pre-test sobre lo que viene (*pretesting effect*: fallar antes de estudiar mejora lo que se aprende despues) | 3 min |
| **Durante** | Curso a 1-1.25x, notas rapidas, pausas para predecir | Nada (no uses IA durante el video: rompe la atencion) | La clase |
| **Despues** | Explicacion oral desordenada (como hoy) | Analisis A-E de tu prompt, preguntas, consolidacion. **Nuevo**: propone 3-5 tarjetas de repaso y actualiza la nota | 10-20 min |
| **Repaso** | Sesion diaria corta de tarjetas pendientes, de todos los temas mezclados | Opcional: evalua respuestas abiertas | 10-15 min/dia |
| **Fin de modulo** | Un lab/script/diseño + explicar el modulo completo en 5 min sin notas | Escenario de transferencia ("tienes este sistema, que harias") y veredicto de nivel (reconocimiento/comprension/aplicacion) | 1-2 h |
| **Semanal** | Revision de 15 min | Resume: temas activos, preguntas abiertas, tarjetas con mas fallos (*leeches*), que simplificar | 15 min |

Regla para las tarjetas (para que el repaso no se vuelva memorizar definiciones, coherente con tu seccion 7):
- Una idea por tarjeta. Pregunta de **por que / que pasa si / compara / cuando usar**, no "que es X".
- Maximo 5 por sesion de estudio. Si salen mas, el concepto no esta destilado.
- La tarjeta enlaza a su nota (el repaso fallido abre la nota).

---

## 4. Componentes disponibles y su rol

| Componente | Rol en el sistema | Fortaleza | Limite |
|---|---|---|---|
| Cursos (Udemy, Platzi), libros, docs | Fuente | Estructura y secuencia | Pasivo; el certificado no mide retencion |
| **Claude (claude.ai: Projects)** | Tutor conversacional | Instrucciones de proyecto + archivos de conocimiento persistentes por tema; modo voz en movil; *artifacts* para quizzes interactivos; memoria entre chats | No escribe en tus archivos locales: lo que consolida hay que bajarlo a mano (salvo con conector MCP) |
| **Claude Code** | Tutor + mantenedor de la KB | Lee/escribe `.md` directamente, busca (grep), enlaza, versiona con git; `CLAUDE.md` = el prompt; *skills*/comandos propios (`/session`, `/review`); *output style* "Learning" | Escritorio, entrada por texto (se puede dictar con el dictado de Windows `Win+H`) |
| Conectores MCP remotos en claude.ai | Puente entre el chat (incluido movil) y ULM | El chat lee/escribe la KB en ULM | Requiere OAuth (fase 3 de [PLAN-MCP.md](./PLAN-MCP.md)) |
| ChatGPT (app con voz avanzada, creditos de API) | Conversacion oral fluida; segunda opinion | Mejor experiencia de voz en tiempo real; util para ingles | Otro ecosistema: su memoria no ve tu KB |
| Creditos de API OpenAI (ULM) | Tareas acotadas dentro de ULM (evaluar una respuesta, sugerir tarjetas) | Barato si es una llamada por accion | Cuesta por uso; no reinventar un chat (ver [PLAN-AI-CREDITS.md](./PLAN-AI-CREDITS.md)) |
| Anki (o similar) | Repaso espaciado mientras ULM no lo tenga | Maduro, FSRS incluido, movil | Las tarjetas viven fuera de la KB |
| **ULM** | Panel de notas, repaso FSRS sobre tus notas, registro de sesiones, integracion con checklists | Todo en un lugar, tus datos | Hay que construirlo (fases 1-4) |
| Obsidian (opcional) | Editor/visor local de la KB | Wikilinks, grafo, busqueda, gratis, carpeta de `.md` plana | Otra herramienta; no imprescindible |

> Funcionalidades de Claude que quiza no conoces y aplican aqui (verificar disponibilidad en tu plan al empezar): **Projects** con instrucciones y conocimiento; **memoria** entre chats; **modo voz**; **estilos de respuesta** (incluido uno de aprendizaje que guia con preguntas); **artifacts** (puede generarte un quiz o un mazo de tarjetas interactivo en una pagina); **conectores MCP custom**; en Claude Code: **skills** (instrucciones empaquetadas que se activan por tema), **slash commands** propios, **hooks** (p. ej. commit automatico de la KB al cerrar), **subagentes** y `/output-style learning`.

---

## 5. Opciones de arquitectura

### Opcion A - Claude Project por tema (claude.ai)

- Instrucciones del proyecto = prompt base + `topic.md`. Conocimiento del proyecto = los `.md` de la KB del tema.
- Estudias en web o movil, con voz. Al cerrar la sesion, el agente te da el bloque "Documentation" y tu lo copias al `.md` (o lo descargas).
- Repaso: Anki, o un *artifact* con tarjetas.

| Pro | Contra |
|---|---|
| Cero setup; voz y movil | Copiar/pegar para persistir: friccion que mata el habito |
| Buena UX conversacional | La KB del proyecto se desactualiza respecto a tus archivos |
| | Un proyecto por tema: las conexiones entre temas se pierden |

### Opcion B - KB en git + Claude Code como tutor (recomendada para empezar)

- Repo `knowledge/` (privado, con remoto). `CLAUDE.md` = prompt base. Un `topic.md` por tema. Notas por concepto.
- Comandos propios en `.claude/commands/` (o skills): `/start <tema>` (pre-test + estado), `/explain` (analisis de tu explicacion), `/close` (consolidacion + nota + tarjetas + commit), `/review` (repaso intercalado de pendientes), `/weekly`.
- Las tarjetas viven **dentro de la nota** (seccion `## Review`), asi la KB es la unica fuente.
- Repaso: al principio Anki (importando las tarjetas con un script) o el propio `/review`; luego el panel de ULM.

| Pro | Contra |
|---|---|
| El agente escribe y enlaza la KB sin copiar/pegar | Solo escritorio |
| Ve **toda** la KB: conexiones entre temas reales (tu seccion 8) | Entrada por texto (dictado lo mitiga) |
| Historial git = como evoluciono tu entendimiento | Hay que tener la disciplina de abrir la terminal |
| Formato abierto: sirve con Obsidian, ULM, Anki, cualquier IA | |

### Opcion C - Hibrido: B + ULM como lector + conector MCP (destino)

- Igual que B, mas: la KB se sincroniza (una via, git -> ULM) y ULM ofrece el panel de lectura, el repaso FSRS (web/movil) y el registro de sesiones.
- Con el MCP en claude.ai (OAuth), desde el movil puedes: repasar tarjetas pendientes en conversacion de voz, consultar notas, registrar una sesion. **Escribir notas** desde el movil exige que ULM pase a ser la fuente de la KB (ver principio 6 y decision S3).

| Pro | Contra |
|---|---|
| Lo mejor de A (movil, voz) y de B (KB viva) | Depende de [PLAN-NOTES.md](./PLAN-NOTES.md) y de la fase 3 de [PLAN-MCP.md](./PLAN-MCP.md) |
| Repaso en el celular en tiempos muertos | Mas piezas que mantener |
| ULM cruza estudio con checklists y dashboard | |

### Opcion D - ChatGPT como tutor principal

- Custom GPT / proyecto de ChatGPT con el prompt; voz avanzada para la explicacion oral.

| Pro | Contra |
|---|---|
| La voz en tiempo real mas natural hoy para explicar en voz alta | KB fuera de su alcance (subir archivos a mano), igual que A |
| Usa tus creditos/suscripcion de ChatGPT | Dos ecosistemas para el mismo flujo |

Uso recomendado: **complemento** para sesiones de explicacion oral larga y para ingles, no como sistema principal.

### Opcion E - Tutor propio dentro de ULM (como English)

- ULM orquesta la sesion (pre-test, explicacion grabada -> Whisper -> feedback LLM -> tarjetas) con la API de OpenAI.

| Pro | Contra |
|---|---|
| Experiencia a medida, todo en ULM | Reconstruye un chat que Claude/ChatGPT ya dan mejor, y pagado por uso |
| Datos estructurados (sesiones, niveles) | Mucho codigo antes de saber si se usa |

Veredicto: **no** como tutor general. Si piezas acotadas de una sola llamada (evaluar una respuesta de repaso abierta, sugerir tarjetas desde una nota) cuando el panel ya exista; mismo principio que English: el LLM solo para lo que el codigo no resuelve.

---

## 6. Recomendacion

**B ahora, C como destino, D como complemento de voz. A solo si algun tema lo estudias lejos del PC. E descartada salvo piezas acotadas.**

Razon: el cuello de botella hoy no es la herramienta, es el **repaso espaciado** y que la KB se mantenga sola. B resuelve las dos sin escribir codigo en ULM; C agrega movilidad cuando el habito ya este probado. Construir C antes de 4-6 semanas de B es optimizar algo que todavia no existe.

---

## 7. Estructura de la KB (opcion B/C)

```
knowledge/
  CLAUDE.md                 # prompt base (estable, sin tema)
  conventions.md            # este formato (lo lee el agente)
  topics/
    cybersecurity/
      topic.md              # objetivo, fuente(s), modulos, estado, siguiente paso
      questions.md          # preguntas abiertas del tema (corta, se poda)
  kb/                       # conocimiento por AREA, no por curso
    security/network-segmentation.md
    aws/iam-policy-evaluation.md
  reference/                # lo que se consulta, no se aprende (cheatsheets, comandos)
  practice/                 # labs y scripts, con README de que se probo
```

- **Notas por concepto y por area**, no por curso ni por clase (tu seccion 2). El curso aparece solo en `sources` del frontmatter.
- Nombres en kebab-case, en ingles o español pero consistentes (decision S2).
- Enlaces `[[nombre-de-nota]]` (compatible con Obsidian y resoluble por ULM).

Frontmatter minimo (lo usan Claude, Obsidian y ULM; sin campos que no se vayan a leer):

```markdown
---
title: Network segmentation
area: security
tags: [networking, aws-vpc]
depth: understood        # seen | understood | applied
sources: ["Udemy - Ethical Hacking 2026, sec. 4"]
updated: 2026-12-02
---
# Network segmentation
...cuerpo con la estructura de la seccion 13 de tu prompt (solo las secciones que aporten)...

## Review
- Q: Una app tiene web, API y base en la misma subnet. Que riesgo concreto reduce separarlas y que regla dejarias entre API y base?
  A: Movimiento lateral: si comprometen la web no llegan directo a la base. Solo API -> base en el puerto de la base, por security group de origen, no por CIDR.
- Q: En que se parece un security group a una politica IAM y en que no?
  A: ...
```

`depth` es la escala de tu seccion 5.E; el agente la actualiza con evidencia (aplicaste el concepto en un lab -> `applied`). Sirve para la medida de progreso (seccion 9).

---

## 8. Cambios propuestos al prompt

El prompt actual es bueno: rol claro, anti-complacencia, prioridad aprender > documentar. Ajustes:

| # | Cambio | Por que |
|---|---|---|
| P1 | **Partirlo en 3**: prompt base (secciones 1-20) + `conventions.md` (estructura y formato de la KB) + `topic.md` por tema (hoy la seccion 21) | El prompt base no cambia por tema; el formato lo reusa ULM; el tema evoluciona con su estado |
| P2 | Agregar **protocolo de sesion** con comandos: inicio (leer `topic.md`, pre-test, tarjetas vencidas del tema), explicacion, cierre (consolidacion + tarjetas + actualizar `topic.md`), repaso | Hoy la sesion depende de como empieces el chat; un protocolo la hace repetible |
| P3 | Agregar **reglas de tarjetas** (seccion 3) y que el cierre produzca la seccion `## Review` | Cierra el hueco 1 (repaso espaciado) |
| P4 | Agregar **practica minima por modulo** y el veredicto de nivel al cerrar el modulo | Hueco 5 |
| P5 | La seccion 18 (memoria del agente) depende de la plataforma: en Claude Code la "memoria" es `CLAUDE.md` + la KB; en claude.ai, las instrucciones del proyecto. Reescribirla como "la unica memoria es la KB y `topic.md`" | Evita que el agente guarde conocimiento en su memoria interna |
| P6 | Agregar: "si pido una explicacion antes de intentar, pide primero mi intento" | Mitiga la ilusion de competencia (hueco 4) |
| P7 | Agregar limite de temas activos y que el agente lo señale (tu seccion 17 ya lo sugiere) | Principio 8 |
| P8 | Agregar revision semanal (seccion 3) | Poda `questions.md` y detecta tarjetas problematicas |

Borrador de la seccion nueva (para pegar en el prompt base):

```markdown
# 22. Protocolo de sesion

- "inicio <tema>": lee topics/<tema>/topic.md y questions.md. Dime en 3 lineas donde quede.
  Hazme 2-3 preguntas de pre-test sobre lo siguiente. No las corrijas a fondo: es para activar.
- "explico": aplica las secciones 5-9 a mi explicacion.
- "cierre": consolida (seccion 16), actualiza o crea las notas en kb/, agrega como maximo 5
  tarjetas en la seccion ## Review de cada nota (pregunta de por que / que pasa si / compara;
  nunca "que es X"), actualiza depth con evidencia, y actualiza topic.md (estado y siguiente paso).
- "repaso": toma tarjetas de cualquier tema, mezcladas. Muestra solo la pregunta, espera mi
  respuesta, evalua (again / hard / good / easy) y explica solo si fallo.
- "fin de modulo": escenario de transferencia + veredicto de nivel + propuesta de un lab.
```

---

## 9. Medicion (pocas metricas, accionables)

| Metrica | Fuente | Para que |
|---|---|---|
| Retencion en repaso (% "good/easy") | Anki/ULM | Si baja de ~85%, las tarjetas son malas o hay demasiados temas |
| Tarjetas vencidas sin repasar | Anki/ULM | Si crece, el sistema esta sobredimensionado: menos tarjetas |
| Conceptos por `depth` por tema | Frontmatter | Progreso real: cuantos llegaron a `applied` |
| Sesiones/semana y minutos | `topic.md` o ULM | Constancia |
| Labs cerrados por modulo | `practice/` | Practica minima |

No medir: % de curso completado, numero de notas, numero de tarjetas.

---

## 10. Fases

| # | Fase | Codigo en ULM | Estado |
|---|---|---|---|
| 0 | **Metodo sin codigo**: repo `knowledge/` con remoto privado, prompt partido (P1-P8), comandos de Claude Code, tema activo (ciberseguridad) migrado a la estructura; repaso con `/review` o Anki. 4-6 semanas. | No | Pendiente |
| 1 | Panel de notas en ULM (lectura, categorias, busqueda) + sync git -> ULM. [PLAN-NOTES.md](./PLAN-NOTES.md) fases 1-2 | Si | Pendiente |
| 2 | Repaso FSRS en ULM sobre las tarjetas `## Review`; reemplaza Anki y el mock "Study & review". [PLAN-NOTES.md](./PLAN-NOTES.md) fase 3 | Si | Pendiente |
| 3 | Tools MCP de conocimiento (buscar/leer notas, tarjetas vencidas, registrar repaso y sesion); repaso por voz desde claude.ai movil | Si | Pendiente (depende de [PLAN-MCP.md](./PLAN-MCP.md) fase 3) |
| 4 | Sesiones de estudio en ULM: registro (tema, minutos, tipo), tarea "estudio" en checklists, tarjeta en el dashboard; evaluacion LLM de respuestas abiertas si hace falta | Si | Pendiente |

Criterio para pasar de fase 0 a 1: llevar 4 semanas con repaso casi diario y que la friccion real sea "quiero repasar desde el celular / ver mis notas fuera del PC". Si la friccion es otra, ajustar el metodo antes de construir.

---

## 11. Decisiones abiertas

| id | Tema | Opciones | Recomendacion |
|---|---|---|---|
| S1 | Repaso en fase 0 | Anki (importando `## Review`) vs comando `/review` de Claude Code | `/review` primero (cero herramientas nuevas); Anki si quieres movil antes de la fase 2 |
| S2 | Idioma de las notas | Español vs ingles | Ingles para titulos, nombres y terminos tecnicos (lo que buscas y lees en docs); cuerpo en el idioma en que piensas. Escribir el cuerpo en ingles es practica gratuita de [PLAN-ENGLISH-V2.md](./PLAN-ENGLISH-V2.md), pero no a costa de entender |
| S3 | Fuente de la KB a largo plazo | Git (ULM espejo) vs ULM (git como export) | Git mientras escribas desde el PC. Cambiar solo si escribir desde el movil se vuelve necesario de verdad |
| S4 | Donde vive `knowledge/` | Repo nuevo vs dentro de `ulm-repository` | Repo nuevo: la KB es tuya, no del proyecto ULM; `ulm-repository` es contenido tecnico del proyecto |
| S5 | Tutor de voz | Claude voz vs ChatGPT voz | Probar ambos una semana con la misma explicacion; quedarse con uno |
| S6 | `prompt.txt` | Mantenerlo en `Study-guide` vs moverlo al repo `knowledge/` | Moverlo (versionado junto a la KB que gobierna) |
