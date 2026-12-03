# ULM - English Teacher

Estado: fases 1-6 implementadas (banco, practica, speaking, feedback, sugerencia de nivel). Falta la prueba completa en el navegador.

## Resumen

Practicas cortas en torno a **una palabra**, con pasos fijos:

```
Vocabulario -> Listening -> Writing (dictado + respuesta) -> Speaking (lectura + libre) -> Cierre
```

Principio rector: **el LLM solo hace lo que no se puede resolver con codigo**.

| Tarea | Quien | Nota |
|---|---|---|
| Elegir la palabra, validar lo escrito, diff de lectura/dictado, sugerir nivel | Codigo | Gratis y determinista |
| Imagen | ARASAAC / Pexels / Openverse, resuelta una vez y guardada (D2) | El LLM no es buena fuente de URLs |
| Audio del listening | `speechSynthesis` del navegador (D11) | Gratis; calidad variable por dispositivo |
| Frases, consignas, texto de lectura, pregunta, pista, sinonimos | LLM, **una vez por palabra+nivel** en un banco compartido | Reutilizado entre usuarios |
| Transcribir la voz | OpenAI `whisper-1` (D17), modelo en config | |
| Feedback final | LLM, **solo si el usuario lo pide** | Unico paso que necesita criterio |

## Como esta implementado

### Banco compartido (admin)

- **Lista de palabras (D27)**: CEFR-J Vocabulary Profile 1.5 (A1-B2) + Octanove C1/C2 (CC BY-SA), via `openlanguageprofiles/olp-en-cefrj`. Solo sustantivos, verbos y adjetivos (D28); una entrada por palabra, prioridad sustantivo > verbo > adjetivo y el nivel mas bajo (D29). Datos en `ulm-core/app/data/english/`.
- **Llenado desde Settings -> System -> English bank** (D18): `POST /system/english/levels/{level}/fill` procesa ~10 palabras por llamada; **el front la repite** y muestra progreso. Sin colas ni jobs: un request largo en Cloud Run es fragil y la CPU no se garantiza fuera del request. Cada llenado agrega hasta 100 palabras (D26).
- **Idempotente (D25)**: solo completa lo faltante; nunca regenera lo existente (no paga de nuevo, no borra la curacion, no rompe practicas guardadas).
- **Pipeline por palabra** (`EnglishBankService`): imagen candidata -> contenido del nivel con LLM (las ~10 del lote en una sola llamada, salida estructurada) -> validacion en codigo (la frase contiene la palabra, el texto empieza con la frase y termina en `?`, largos). Falla -> un reintento -> `pending_review`.
- **Imagenes (D24, D32)**: pictograma ARASAAC para verbos/adjetivos, foto Pexels para sustantivos (sin `PEXELS_API_KEY` todo sale de ARASAAC); Openverse solo si ninguna devolvio nada (cupo 20/min, 200/dia). Aprobacion automatica; curacion posterior en el admin (cambiar imagen, deshabilitar palabra).
- **Sinonimos (D30)**: los genera el LLM con el contenido; solo se aceptan los del mismo largo y patron que la palabra (casillas de largo fijo).
- **Pista (D34)**: generada con el contenido (`PROMPT_VERSION` 2); se valida que no contenga la palabra, sus sinonimos ni su traduccion.
- Modelo del banco y del feedback: `ENGLISH_MODEL` (D31), el mas barato con salida estructurada.

### Practica (usuario)

- `GET /english/practices/next` devuelve todo (imagen, pos, largo, pista, respuesta + sinonimos, contenido) y **no guarda nada**. La practica vive en memoria del front (`usePractice`, maquina de estados) hasta el cierre (D8): recargar = empezar de cero.
- **Seleccion de palabra**: palabras `approved` del nivel con contenido `approved`, sin las dominadas; ~30% una ya practicada (la mas antigua primero), si no una nueva; nunca la anterior. Sin candidatas (D19): se repiten las dominadas y se sugiere subir de nivel.
- **Vocabulario**: validacion solo en el front contra respuesta y sinonimos (D10), sin tiempo limite ni registro de intentos (D9). "Show hint" y "Show word" (marca `revealed`).
- **Listening**: `speechSynthesis` con velocidad por nivel; los botones se habilitan tambien por tiempo estimado si `onend` no llega (bug de Chrome).
- **Writing (D33)**: fase 1 dictado (`POST /english/dictation/check`, diff por palabras, sin LLM; el backend recalcula `dictation_match_pct` al guardar); fase 2 respuesta con minimo de caracteres por nivel.
- **Speaking**: `MediaRecorder` -> `POST /english/speech` (multipart, `phase=reading|free`) -> `SpeechTranscriber`. Nunca se pasa el texto esperado como prompt (un ASR "adivina" palabras; con prompt ocultaria los errores). En `reading` el backend calcula el diff contra el texto. **No se guarda el audio** (D15). Sin microfono: se puede saltar.
- **Cierre**: la practica se guarda al llegar (D21) y actualiza `eng_user_words` en la misma transaccion. Check "I know this word" marcado por defecto si no revelo (D4); oculto si la palabra ya era dominada (deshacer esta fuera de v1, D20).
- **Feedback** (`POST /english/practices/{id}/feedback`): 1 llamada, devuelve correcciones + `memory_update` para `eng_user_memory` (resumen corto que da contexto entre practicas sin historial). Se guarda; verlo de nuevo no paga.
- **Sugerencia de nivel** (reglas, sin LLM), sobre las ultimas 10 practicas: subir si ≥80% sin revelar, ≥80% sin "show text" y ≥90% de coincidencia en lectura (las 3); bajar si 2 de 3 en ≤30/30/60. "No por ahora" la silencia 10 practicas. Solo niveles con banco.
- Tabla de configuracion por nivel en `english_levels.py` (pista de 1a letra, velocidad TTS, largos, minimos, idioma de instrucciones: español en A1-A2).

### Datos, API y permisos

- Prefijo `eng_`. Banco sin `user_id`: `eng_words`, `eng_word_images`, `eng_word_contents` (unico por palabra+nivel). Por usuario: `eng_user_settings`, `eng_practices` (columnas estructuradas, no JSON: futuro dataset), `eng_user_words`, `eng_practice_feedback`, `eng_user_memory`.
- **`ai_usage_events`** (transversal, D6): toda llamada pagada registra su consumo **en el momento** (`AiUsageRecorder`), no con la practica: si el usuario recarga tras transcribir, el gasto igual queda registrado. Es el *chokepoint* del futuro control de creditos (D7, D23: saldo en creditos, no tokens).
- Permiso `english` sin `.ai` (D7); rutas `/system/english/*` solo admin.
- Decision consciente: el front arma la practica y la envia al final; un usuario podria alterar lo que guarda. En una app personal no afecta a nadie mas.

| Pieza | Backend (`ulm-core`) | Frontend (`ulm-web`) |
|---|---|---|
| Banco | `english_wordlist.py`, `english_content.py`, `english_bank_service.py`, `integrations/image_search.py` | `EnglishBankPanel.vue` |
| Practica | `english_practice_service.py`, rutas `/english/*` | `/admin/english` (`EnglishPage.vue`, `usePractice`, `components/english/*`), `EnglishLevelPanel.vue` |
| Speaking | `integrations/speech_client.py`, `english_reading_diff.py`, `english_speech_service.py` | `lib/recorder.ts`, `SpeakingStep.vue` |
| Feedback | `english_feedback.py`, `english_feedback_service.py` | `FeedbackPanel.vue` |
| Nivel | `english_level_suggestion.py` | banner en `EnglishPage.vue` |

### Licencias y riesgos aceptados

- **ARASAAC es CC BY-NC-SA (no comercial)** y exige el credito junto al pictograma; Octanove es share-alike. Si ULM cobra, hay que reemplazarlas.
- `whisper-1` puede normalizar errores del usuario (transcribio un tono puro como "oh"): se cambia por config.
- Acertar una vez marca la palabra como dominada por defecto: el banco se consume rapido.
- La lista filtrada trae palabras dificiles de dibujar (*remember*, *let*): revisarlas en la curacion.

## Siguientes pasos

1. **Prueba completa en el navegador**: Fill bank del nivel propio, curar imagenes, practica con microfono real y feedback; asignar el permiso `english` a quien corresponda.
2. Trabajo futuro (fuera de v1):

| Tema | Que |
|---|---|
| Control de creditos transversal | Saldo por usuario, botones que consumen marcados (`AiActionButton`) y deshabilitados sin saldo. Base: `ai_usage_events` |
| Pronunciacion | Azure Pronunciation Assessment para la lectura (puntaje por palabra/fonema) |
| Transcripcion | Comparar `whisper-1` vs `gpt-4o-mini-transcribe`; faster-whisper autoalojado |
| Writing | LanguageTool como pre-revision gratuita antes del LLM (D22) |
| Modelos clasicos | Regresion para sugerir nivel y para la dificultad real de cada palabra (requiere volumen) |
| Deshacer "la domino" / repeticion espaciada | Lista de dominadas reactivables; SM-2/FSRS si el check binario no alcanza |
| Cierre | Resumen del dia; integracion con checklists |
| Audio | TTS pagado + cache en R2; guardar audio para re-escucha |
| Banco | Imagenes generadas; regenerar contenido con versionado; Batch API; reemplazar ARASAAC si se cobra |
| Practica | Retomar tras recargar; topes diarios por usuario |
| Dev | Tunel HTTPS (`cloudflared`) para probar el microfono desde el celular |
