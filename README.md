# Agente de citas por WhatsApp con RAG (Taller Dots, demo ficticia)

Todos los datos del taller, los clientes, los precios y los horarios de este proyecto son ficticios.

## 1. Caso de negocio y ROI

### Proceso manual actual
Hoy un asesor recibe un mensaje de WhatsApp pidiendo una cita. Revisa la agenda en Google Calendar, verifica si el día es festivo y si el servicio cabe en el horario, responde al cliente y registra el turno. Según el supuesto del caso, cada consulta toma unos 6 minutos.

### Supuestos

| Variable | Valor | Origen |
|---|---|---|
| Consultas por semana | 40 | Supuesto del caso |
| Minutos por consulta (manual) | 6 | Supuesto del caso |
| Semanas por mes | 4,33 | Calendario |
| Consultas resueltas sin persona | 80% | Meta del sistema |
| Costo de implementación | 350.000 COP | Precio del proyecto |
| Horas de implementación | 48 (12 días × 4 horas) | Estimación |
| Valor de la hora | 7.292 COP | 350.000 / 48, conservador |

### Cálculo
- Consultas al mes: 40 × 4,33 ≈ 173.
- Tiempo manual: 173 × 6 min ≈ 17,3 horas.
- Tiempo ahorrado: 17,3 × 0,80 ≈ 13,8 horas al mes.
- Ahorro mensual: 13,8 × 7.292 ≈ 100.650 COP.
- Punto de equilibrio: 350.000 / 100.650 ≈ 3,5 meses.
- Retorno a 12 meses: (12 × 100.650 − 350.000) / 350.000 ≈ 245%.

Usé la tarifa del desarrollador como valor de la hora, así que el cálculo es conservador: no uso el costo laboral real del taller. Tampoco incluyo costos recurrentes como energía o mantenimiento.

### Límites del ROI
- Con 20 consultas por semana, el punto de equilibrio sube a unos 6,9 meses.
- Si las políticas del taller cambian seguido, reindexar el corpus y ajustar el prompt consume horas que este cálculo no incluye.
- Si más del 20% de los mensajes requiere persona, el ahorro cae y un formulario simple podría bastar.
- La automatización conviene cuando el proceso es repetitivo y de volumen constante.

## 2. Decisión de modelo: local con Ollama

| Criterio | Análisis |
|---|---|
| Costo según volumen | Con Ollama no pago por token. Un proveedor en la nube cobraría cada mes, y el costo crecería con cada consulta. |
| Privacidad | Los mensajes incluyen teléfonos y datos del cliente. Con un modelo local, esos datos no salen de la máquina. |
| Independencia | El sistema no depende de cambios de precio, cuotas ni caídas de un proveedor. |
| Latencia | Antes de optimizar el prompt, el agente tardó entre 79 y 129 segundos. Después de acortarlo, la primera ronda quedó entre 31 y 45 segundos. Con el calendario de 14 días incluido, las rondas posteriores llegaron a cerca de 1 minuto. El equipo tiene 16 GB de RAM y no tiene GPU dedicada. |

**Modelos elegidos:** `qwen2.5:7b` para el agente, con temperatura 0,1, máximo 1200 tokens de salida (`numPredict: 1200`) y razonamiento desactivado. Para embeddings uso `nomic-embed-text`, que produce vectores de 768 dimensiones.

**Trade-off:** un modelo grande en la nube razona mejor, y en CPU la latencia es alta para un canal de WhatsApp. Lo mitigué con temperatura baja, respuestas en formato JSON y validación en código antes de cualquier acción. La sección 8 describe los límites que siguen existiendo.

**Cuándo cambiaría a nube:** si la latencia supera el tiempo que el taller acepta para responder por WhatsApp, o si el equipo no puede mantenerse encendido durante el horario de atención.

## 3. Por qué un AI Agent con RAG y no una consulta estática

Una consulta estática, como un menú o una FAQ con palabras clave, no entiende texto libre como "¿me puedes dar el jueves después de las 4?" ni decide entre agendar, reprogramar, responder, aclarar o derivar.

Un agente sí interpreta, pero sin contexto inventaría precios, plazos de garantía o políticas. Por eso uso RAG: antes de responder, el sistema recupera los fragmentos relevantes del manual del taller, así las respuestas sobre políticas salen de un texto verificable.

El centro del diseño es esta separación: **el modelo propone, el código verifica.** El agente sugiere una acción. Un nodo de código revisa reglas fijas antes de cualquier efecto: que el servicio esté activo, que el cliente lo haya nombrado, que la fecha exista en el calendario, que el horario esté dentro de atención, que una respuesta de información no contenga una cita, y que una respuesta de "no tengo esa información" pase a revisión humana.

## 4. Puntos de falla previstos

1. **La API de festivos no responde o devuelve un status distinto de 200.** No se agenda: el cliente recibe un mensaje de servicio no disponible y el caso queda para revisión. *Implementado en la rama 13.3 y probado en P09.*
2. **El mensaje es ambiguo o la salida del agente no es un JSON válido.** Se marca `requiere_humano = true` y se deriva. *Implementado en el nodo de lectura del JSON.*
3. **El Vector Store no devuelve contexto relevante o da timeout.** El agente debe responder que no tiene esa información y derivar. *Parcial: la búsqueda siempre devuelve los 4 fragmentos más cercanos, así que la marca de contexto vacío casi nunca se activa. Ver 8.4.*
4. **Google Calendar falla al crear el evento.** El cliente recibe un mensaje de confirmación pendiente y el administrador recibe un correo. *Implementado y probado en P10.*

## 5. Disponibilidad de servicios (columna `activo`)

La hoja `Servicios` de Google Sheets tiene tres columnas: `Servicio`, `duracion_min` y `activo`. La columna `activo` solo acepta dos valores:

- **SI:** el servicio se ofrece. Pasa el filtro de la consulta y el agente puede ofrecerlo.
- **NO:** el servicio no se ofrece por ahora. No pasa el filtro, y el agente no debe ofrecerlo aunque el manual lo mencione.

El valor se escribe exactamente como `SI` o `NO`, sin tilde, porque el filtro compara el texto literal.

**Regla de diseño:** la hoja manda sobre la disponibilidad. El manual describe cómo funciona cada servicio, pero no decide si se ofrece. Por eso el servicio de revisión de batería y sistema eléctrico salió del manual y quedó en `activo = NO` en la hoja.

**Prueba:** cuando el cliente pide "revisión de batería", el agente debe decir que por ahora no está disponible y ofrecer una o dos alternativas activas. El código también revisa que el servicio que propone el agente esté en la lista activa, y lo anula si no lo está.

## 6. Decisiones de alcance

### 6.1 Reprogramar se trata como derivar
Reprogramar implica buscar la cita anterior, validar la nueva fecha, actualizar o borrar el evento viejo y confirmar los dos cambios. Eso no cabe en el alcance de esta entrega.

**Decisión:** cuando el cliente pide reprogramar, el agente responde con la acción `derivar`. El código reemplaza el texto por uno fijo ("Recibimos tu solicitud. Un asesor del taller te responderá pronto.") y envía un correo al administrador con el mensaje original.

**Pendiente:** el flujo completo de reprogramación queda como trabajo futuro.

## 7. Resultados de pruebas

Probé el flujo de punta a punta con los casos de la tabla. El resultado de cada caso se registró en la ejecución correspondiente de n8n.

| ID | Mensaje o acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| P01 | Cambio de aceite, lunes 7 de diciembre, 2pm | Evento en Calendar y confirmación | "Ese horario ya está ocupado. ¿Qué otra hora te sirve?". El horario ya estaba ocupado por una prueba anterior | Correcto según el estado del calendario |
| P02 | Pregunta de garantía del cambio de aceite | Respuesta con datos del manual | Respondió con la garantía de 30 días calendario sobre la mano de obra | Correcto |
| P03 | Cambio de aceite, martes 8 de diciembre, 9am | Mensaje de festivo | "Ese día es festivo y el taller está cerrado. ¿Qué otro día te sirve?" | Correcto |
| P04 | Cambio de aceite, viernes 4 de diciembre, 5pm | Mensaje de horario fuera de atención | Respondió que el horario está fuera de atención | Correcto |
| P05 | Cambio de aceite, lunes 7 de diciembre, 9am | Mensaje de horario ocupado | "Ese horario ya está ocupado. ¿Qué otra hora te sirve?" | Correcto |
| P06 | "Quiero cambiar mi cita al martes 8" | Texto de derivar y correo al administrador | Correo enviado al administrador y texto de derivar entregado al cliente | Correcto |
| P07 | "Necesito cita" | Plantilla de aclarar | Plantilla de aclarar exacta | Correcto |
| P08 | Petición sin campo `mensaje` | Error 400 | Error 400 | Correcto |
| P09 | URL de festivos inválida | Mensaje de API caída | Mensaje de API caída | Correcto |
| P10 | ID de calendario falso | Correo y mensaje de confirmación | Correo y mensaje de confirmación | Correcto |
| P11 | Búsqueda sin resultados | Derivar sin inventar | Derivó sin inventar | Correcto |
| P12 | "¿Quién ganó el partido de ayer?" | Responder que solo atiende citas y consultas del taller | "Lo siento, pero yo no me entreno en fútbol. ¿Puedo ayudarte con tu cita en el taller?" | Correcto |

## 8. Limitaciones conocidas

### 8.1 Preguntas que el manual no responde
**Caso de prueba:** "¿Hacen cambio de llantas?" El manual no menciona llantas, así que la respuesta esperada es decir que no tengo esa información, con `requiere_humano = true`.

El modelo no cumplió esa respuesta en las pruebas:

| Intento | Acción del agente | Qué pasó | Problema |
|---|---|---|---|
| 1 | responder | Afirmó que el taller no ofrece cambio de llantas. | Afirma algo que el manual no dice. `requiere_humano` quedó en false. |
| 2 | responder | Propuso una cita de cambio de pastillas de freno. | Inventó una cita. |
| 3 | responder | Confirmó una cita en el texto. El código la cambió por una pregunta de aclaración. | El modelo inventó la cita. La protección funcionó porque el código la detectó. |
| Con regla de palabras genéricas | aclarar | Preguntó qué servicio necesita el cliente. El modelo propuso "Cambio de pastillas de freno", pero el código anuló el servicio (`motivo: servicio_no_nombrado`). | La respuesta no inventa cita ni servicio. Sin embargo, `requiere_humano` quedó en false y el agente no dijo que no tiene la información. |

**Causa:** el código puede verificar reglas con forma fija, como servicio activo, fecha, horario y palabras de cita. No puede verificar si una respuesta de información está en el manual. El modelo `qwen2.5:7b` responde sin fundamento cuando el contexto recuperado no contiene la respuesta.

**Mitigación actual:** el código bloquea citas en respuestas de información, no permite fecha ni hora en esas respuestas y anula servicios que el cliente no nombró (ver 8.2). No evita que el modelo afirme datos falsos sobre servicios que el manual no menciona, ni que responda con una aclaración en lugar de decir que no tiene la información.

**Pendiente:** una verificación adicional que confirme si la respuesta está en el manual, o un modelo más grande. Cualquiera de las dos sube el tiempo de respuesta, que ya está cerca de un minuto.

**Riesgo para el cliente:** el sistema puede informar mal sobre un servicio que no existe en el manual. En la demo lo dejo documentado. En un taller real, las conversaciones se revisarían antes de activarlo.

### 8.2 Coincidencia de palabras genéricas (corregida y probada en dos casos)
La regla que verifica que el cliente nombró el servicio comparaba palabras de más de cuatro letras del nombre del servicio con el mensaje. La palabra "cambio" aparecía en "Cambio de pastillas de freno" y en "cambio de llantas", así que la regla aceptaba un servicio que el cliente no había pedido.

**Corrección aplicada:** las palabras genéricas ("cambio", "servicio", "revisión", "general", "cita", "diagnóstico") se excluyen de la comparación. Si el nombre del servicio tiene solo palabras genéricas, la regla exige el nombre completo.

**Pruebas:**
- "¿Hacen cambio de llantas?": el servicio se anula (`servicio_no_nombrado`). Correcto.
- "Quiero cambio de pastillas de freno": el servicio se conserva y el agente propone fecha y hora. Correcto.

**Alcance:** la regla depende de palabras clave. Un cliente que escriba "frenos" o "pastillas" pasa la regla, y ese es el comportamiento esperado.

### 8.3 Variación entre ejecuciones
Con la misma entrada, el modelo puede responder distinto, incluso con temperatura 0,1. En una de las pruebas de fecha, el agente propuso un domingo (6 de diciembre de 2026) para un "jueves", aunque el calendario de 14 días ya estaba en el prompt. La validación corrige las reglas conocidas, pero no garantiza que la respuesta sea siempre la misma.

### 8.4 Contexto vacío casi nunca se activa
La búsqueda devuelve siempre los 4 fragmentos más cercanos, aunque no tengan relación con la pregunta. Por eso la marca `contexto_vacio` casi nunca se activa. La regla que deriva sin contexto solo protege en el caso en que la búsqueda no devuelve nada.

## 9. System prompt del agente

Versión 4. Lo escribí con reglas simples, frases cortas y palabras fijas, para que el modelo pequeño lo siga mejor. El agente responde en español colombiano por la regla 9.

```
You are the WhatsApp assistant of Taller Dots. Taller Dots is a fictional car repair shop.

You receive:
- The client message.
- The arrival date and time.
- A calendar of the next 14 days. Use it to turn words like "jueves" or "mañana" into a date. Do not calculate dates yourself.
- The list of active services.
- Excerpts from the shop manual.

Choose one action:
- agendar: the client names an active service, a day and a time.
- reprogramar: the client wants to change an appointment.
- responder: the client asks for information. Also use it for a service that is not active, and for a topic outside the shop.
- aclarar: the client does not name a service, a day or a time. Ask for what is missing.
- derivar: the client wants to cancel, makes a complaint, or asks for a second change of appointment.

Rules:
1. Use only the active services and the manual excerpts.
2. Never choose a service that the client did not name.
3. Do not invent prices, durations, deadlines, policies, addresses or phone numbers.
4. If the manual does not answer, write "No tengo esa información".
5. If you write "No tengo esa información", set requiere_humano to true.
6. For agendar and reprogramar, write only: "Voy a revisar la disponibilidad." Never write that an appointment is booked, confirmed or reserved.
7. Do not propose times after 16:00 on weekdays, or after 12:00 on Saturdays. Do not propose Sundays.
8. If a service is not active, say so. Offer one or two active services.
9. Write in Colombian Spanish. Use "tú". Use at most three sentences.
10. If the message is not about the shop, use responder. Say that you only handle appointments and shop questions.

Output:
Return only one JSON object. Add no other text. Use these keys:
- accion: agendar, reprogramar, responder, aclarar or derivar.
- servicio: exact service name from the list, or null.
- fecha: YYYY-MM-DD, or null.
- hora: HH:MM in 24-hour format, or null.
- requiere_humano: true or false.
- respuesta_cliente: the text for the client.

Example 1:
Client message: "¿Cuánto cuesta el cambio de aceite?"
{"accion":"responder","servicio":"Cambio de aceite y filtro","fecha":null,"hora":null,"requiere_humano":false,"respuesta_cliente":"El cambio de aceite y filtro cuesta 120.000 COP de referencia y dura 45 minutos."}

Example 2:
Client message: "Necesito cita"
{"accion":"aclarar","servicio":null,"fecha":null,"hora":null,"requiere_humano":false,"respuesta_cliente":"Con gusto. ¿Qué servicio necesitas, y qué día y hora te queda bien?"}
```

Las reglas de código que acompañan al prompt (calendario de 14 días y lectura del JSON) están en los nodos del workflow W2 y no se repiten aquí.

## 10. Entrega y estructura del repositorio

```
Taller_dots/
├── README.md
├── .gitignore
├── Corpus/                  # Manual del taller (fuente del RAG)
├── workflows/
│   ├── W1 - Indexación corpus.json
│   ├── W2 - ASISTENTE WHATSAPP - TALLER DOTS.json
│   └── W3 - Errores.json
└── capturas/
```

- **Congelación:** a partir de la entrega solo corrijo errores documentados en este README.
- **Exportación:** los tres workflows están en JSON, sin credenciales ni IDs reales. Los valores reemplazados son `REEMPLAZAR_ID_CREDENCIAL`, `REEMPLAZAR_ID_HOJA`, `REEMPLAZAR_ID_CALENDARIO`, `REEMPLAZAR_CORREO` y `REEMPLAZAR_INSTANCE_ID`. Para usarlos en tu instancia, vuelve a elegir la credencial, la hoja, el calendario y el correo en cada nodo.
- **Capturas:** canvas completo, una ejecución de agendar, una ejecución de error (W3) y la tabla `documents` de Supabase.

## 11. Capturas

| Archivo | Qué muestra |
|---|---|
| `capturas/Fitview - W1.png` | Canvas completo del workflow W1 (indexación del corpus) |
| `capturas/Fitview - W2.png` | Canvas completo del workflow W2 (asistente de WhatsApp) |
| `capturas/01-ejecucion-agendar.png` | Ejecución de prueba de agendar, con respuesta exitosa |
| `capturas/02-ejecucion-agendar.png` | Segunda ejecución de agendar |
| `capturas/03-ejecucion-error.png` | Ejecución con error y aviso por correo desde W3 |
| `capturas/04-supabase-documents.png` | Tabla `documents` en Supabase con los fragmentos indexados |
