# ULM - Nuevas formas de estudiar ingles

Ultima actualizacion: 2026-12-02 (**v1 del plan, sin empezar**; recomendacion en la seccion 4)
Ampliar el aprendizaje de ingles mas alla de la practica por palabra de [ENGLISH-TEACHER-PLAN.md](../technical/functionalities/ENGLISH-TEACHER-PLAN.md): habitos fuera de ULM y pocas funcionalidades nuevas en ULM. No repite su lista de "Siguientes pasos" (pronunciacion Azure, LanguageTool, repeticion espaciada, etc.): la referencia.

---

## 1. Diagnostico

La practica actual cubre bien vocabulario + las 4 habilidades **alrededor de una palabra**. Lo que no cubre:

| Hueco | Por que importa |
|---|---|
| Volumen de *input* comprensible | Se adquiere idioma escuchando/leyendo mucho a un nivel apenas superior al propio (*comprehensible input*, i+1). 10 min de practica no dan volumen |
| Conversacion real (turnos, presion de tiempo) | Hablar fluido es una habilidad distinta de leer en voz alta o responder una pregunta |
| Ingles de tu trabajo | Como ingeniero, tu ingles util es tecnico: explicar un diseño, una entrevista, una reunion, documentacion |
| Errores recurrentes | El feedback corrige una practica, pero no hay seguimiento de *tus* errores que se repiten |
| Medida externa | El nivel sugerido es interno; falta calibrarlo contra una prueba estandar |

---

## 2. Formas nuevas (fuera de ULM)

| Forma | Como | Frecuencia | Costo |
|---|---|---|---|
| **Explicar en ingles lo que estudias** | En la sesion de [PLAN-STUDY.md](./PLAN-STUDY.md), una vez por semana haces la explicacion oral en ingles; el agente corrige contenido **e** idioma por separado | 1/semana | 0 (suscripcion) |
| **Entrevistas simuladas por voz** | ChatGPT voz o Claude voz en rol de entrevistador tecnico (system design, behavioral); al final, lista de errores | 1/semana | 0 (suscripcion) |
| *Shadowing* | Repetir en voz alta, pegado al audio, frases de una charla tecnica (conferencias, podcasts de ingenieria) | 10 min, 3/semana | 0 |
| Input extensivo | Charlas tecnicas y podcasts sin subtitulos en español; documentacion y blogs de ingenieria en ingles; series con subtitulos en ingles | Diario, en tiempos muertos | 0 |
| Escritura publica | Publicar algunas notas de la KB como posts en ingles en tu blog de ULM | 1-2/mes | 0 |
| Tutor humano | 30 min/semana (Preply, italki, Cambly): conversacion con presion real y correccion de pronunciacion que la IA aun hace mal | 1/semana | Pago |
| Calibracion | Prueba estandar gratuita (p. ej. EF SET) cada 3 meses | Trimestral | 0 |

---

## 3. Funcionalidades nuevas en ULM (candidatas)

| # | Funcionalidad | Como | Costo IA | Valor |
|---|---|---|---|---|
| E1 | **Cuaderno de errores** | El feedback ya devuelve correcciones: guardarlas como errores tipificados (gramatica, colocacion, pronunciacion, vocabulario); los recurrentes se vuelven tarjetas de repaso (mismo FSRS de [PLAN-NOTES.md](./PLAN-NOTES.md)) | 0 extra (sale del feedback que ya se paga) | Alto |
| E2 | **Topic talk** | Elegir una nota de tu KB (o un tema libre), hablar 2 min, Whisper transcribe, feedback LLM de idioma + claridad; reusa el pipeline de speaking | 1 transcripcion + 1 llamada | Alto: une estudio tecnico e ingles |
| E3 | Registro de exposicion | Minutos de listening/speaking/lectura por dia (manual o desde la practica); tarea en checklists | 0 | Medio: constancia |
| E4 | Shadowing guiado | Frase por frase con TTS, grabas, diff de lectura existente (`english_reading_diff.py`) | 1 transcripcion por frase o por bloque | Medio |
| E5 | Conversacion en tiempo real (OpenAI Realtime) | Voz a voz dentro de ULM | Alto (audio por minuto) | Bajo frente a usar la app de ChatGPT/Claude con la suscripcion |

---

## 4. Recomendacion

1. **Ya, sin codigo**: explicacion en ingles semanal dentro del estudio + entrevista simulada semanal por voz + input extensivo diario. Es donde mas se gana por hora.
2. **En ULM**: E1 primero (barato, reusa lo existente, ataca errores reales), luego E2 (une [PLAN-STUDY.md](./PLAN-STUDY.md) con ingles). E3 si E1-E2 se usan. E4 si la pronunciacion resulta ser el cuello de botella. **E5 no**: la app de voz con suscripcion hace lo mismo sin costo por minuto.
3. Considerar tutor humano si a los 3 meses la calibracion externa no se mueve.

---

## 5. Fases

| # | Fase | Estado |
|---|---|---|
| 0 | Habitos fuera de ULM (seccion 2) + primera calibracion | Pendiente |
| 1 | E1 cuaderno de errores (tabla `eng_user_mistakes`, extraccion desde el feedback, vista y repaso) | Pendiente (repaso depende de FSRS de [PLAN-NOTES.md](./PLAN-NOTES.md)) |
| 2 | E2 topic talk | Pendiente |
| 3 | E3/E4 segun uso | Pendiente |
