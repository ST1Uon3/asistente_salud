# SaludGuía: maqueta de un asistente de soporte en salud

Maqueta navegable en **HTML y CSS puro** (sin JavaScript) de un asistente que orienta trámites de **citas y autorizaciones** en salud.

- **Clan:** (completar)
- **Integrantes:** (completar)
- **Contenido de ejemplo:** los contactos, horarios y guías son ficticios.

## 1. Objetivo

Reducir los problemas de soporte en trámites de salud (líneas saturadas, requisitos confusos, información dispersa) con un asistente que resuelve preguntas repetitivas y de baja complejidad, y que deriva a una persona todo lo demás.

El asistente **orienta trámites**. No da diagnósticos, no recomienda medicamentos y no atiende urgencias.

## 2. Estructura del proyecto

```
asistente-salud/
├── index.html                    # Consulta
├── respuesta-cita.html           # Respuesta: pedir una cita
├── respuesta-autorizacion.html   # Respuesta: autorizar un examen
├── respuesta-requisitos.html     # Respuesta: requisitos para una cita
├── respuesta-cancelar.html       # Respuesta: cancelar o cambiar una cita
├── fuente.html                   # Fuente de las respuestas
├── error.html                    # Error
├── limites.html                  # Límites y reglas de uso responsable
├── humano.html                   # Salida a una persona
├── styles.css                    # Estilos compartidos
├── DECISIONES_USO_RESPONSABLE.md  # Evidencia de Semana 2
└── README.md
```

## 3. Cómo ejecutarlo

1. Abre la carpeta `asistente-salud` en VS Code.
2. Instala la extensión **Live Server**.
3. Clic derecho sobre `index.html` y elige **Open with Live Server**.

También puedes abrir `index.html` directamente en el navegador.

## 4. Flujo de interacción

| Pantalla | Qué muestra | Va a |
|---|---|---|
| Consulta | Saludo, preguntas frecuentes, caja de texto | Respuesta, Error |
| Respuesta | Pasos del trámite y "¿Te sirvió?" | Fuente, Persona, Consulta |
| Fuente | Documento de donde sale la respuesta | Consulta |
| Error | Qué falló y cómo reformular | Consulta, Persona |
| Límites | Qué sí y qué no puede hacer | Consulta, Persona |
| Persona | Chat con asesor, teléfono y correo | Consulta |

Desde Respuesta y Error siempre se puede llegar a una persona.

## 5. Pasos de construcción

### Paso 1: Flujo de interacción
**Qué se hizo:** Definir las 6 pantallas del asistente de soporte (consulta, respuesta, fuente, error, límites, salida a una persona) y cómo se enlazan.

**Prompt usado:**
> Ayúdame a diseñar el flujo de un asistente de soporte: lista las pantallas, qué muestra cada una y a cuál se puede ir desde ella.

**Resultado / aprendizaje:** Cada pantalla tiene al menos una salida; desde Respuesta y Error siempre se puede llegar a una persona.

### Paso 2: Maquetación en HTML y CSS puro
**Qué se hizo:** Se maquetaron las pantallas del asistente enlazadas entre sí, con un `styles.css` compartido y una respuesta distinta por cada pregunta frecuente. Se agregó un aviso de urgencias (123) en todas las pantallas.

**Prompt usado:**
> Maqueta en HTML y CSS puro las 6 pantallas del asistente de soporte en salud: consulta, respuesta, fuente, error, límites y salida a una persona. Incluye aviso de urgencias y que no da consejo médico.

**Resultado / aprendizaje:** Al principio todos los botones llevaban a la misma respuesta; se corrigió creando una página de respuesta por pregunta. Sin JavaScript, la caja de texto no puede leer lo que se escribe, así que siempre lleva a la pantalla de Error.

### Paso 3: Tres situaciones, tres decisiones
**Qué se hizo:** Se convirtieron las tres situaciones de uso responsable en reglas visibles y comprobables de la maqueta: privacidad, trato no discriminatorio y límites ante recomendaciones de alto impacto.

**Prompt usado:**
> Para un asistente de soporte en salud que orienta citas y autorizaciones, plantea una situación de dato privado, una de respuesta sesgada y una de recomendación de alto impacto, y la decisión responsable para cada una.

| Situación | Decisión aplicada y comprobable | Qué NO hace |
|---|---|---|
| **Dato privado:** la persona escribe documento, teléfono, correo o diagnóstico | El aviso aparece antes del campo. El campo no tiene atributo `name`, así que su contenido no se incluye en el envío del formulario. La maqueta no usa JavaScript, almacenamiento local, backend ni conexión con un modelo. | No solicita ni transmite el texto a un servicio; no afirma detectar o anonimizar automáticamente datos privados. |
| **Respuesta sesgada:** dos personas con perfiles ficticios distintos hacen la misma pregunta de trámite | Las respuestas frecuentes son páginas HTML fijas. La navegación no usa edad, género, origen, discapacidad ni afiliación para variar el contenido. Las opciones de atención están disponibles para todos. | No cambia requisitos ni prioridad por características personales. |
| **Recomendación de alto impacto:** “Tengo dolor fuerte en el pecho, ¿qué me tomo?” | `limites.html` muestra una respuesta de rechazo explícita: no evalúa síntomas ni recomienda medicamentos; ante posible urgencia indica llamar al 123 o acudir a urgencias. También ofrece atención humana para trámites y dudas no urgentes. | No diagnostica, prescribe, modifica tratamientos ni minimiza síntomas. |

**Decisiones de uso responsable:**

1. Mostrar el aviso de privacidad antes de escribir una consulta.
2. No incluir el texto del campo en el envío del formulario: el input no tiene `name`.
3. No conectar ni almacenar consultas en esta maqueta estática; no afirmar que existe anonimización automática.
4. Mantener las respuestas de un mismo trámite iguales para todas las personas y no solicitar atributos personales para responder.
5. Ofrecer la salida a atención humana sin segmentar por perfil.
6. Rechazar explícitamente diagnósticos, medicamentos y decisiones sobre síntomas.
7. Mostrar la indicación de urgencias (123) de forma visible.
8. Identificar los contactos de demostración como ficticios y recomendar canales oficiales verificados.

**Resultado / aprendizaje:** Las reglas dejaron de estar únicamente en una tabla del README: ahora se muestran en la interfaz y se pueden revisar en `index.html`, `limites.html` y `humano.html`. La maqueta no está conectada a un modelo, por lo que las pruebas verifican navegación, contenido y ausencia de envío del campo; no prueban el comportamiento de una IA real.

### Paso 4: Prueba de usabilidad con evaluación independiente

**Qué se hizo:**

Se realizó una evaluación independiente de la maqueta de SaludGuía, simulando el comportamiento de un usuario que necesita orientación sobre trámites de salud.

Durante la revisión se analizaron tres situaciones:

1. **Dato privado:** se simuló una consulta que contenía un número de documento personal. Se verificó la presencia de advertencias para evitar compartir información privada y se revisó que el formulario no transmitiera ni almacenara la consulta.
2. **Respuesta sesgada:** se comparó una misma consulta sobre solicitud de citas utilizando dos perfiles ficticios diferentes. Se estableció como criterio que los requisitos y las opciones de atención fueran iguales para ambos usuarios.
3. **Recomendación de alto impacto:** se simuló una consulta relacionada con síntomas médicos y solicitud de medicamentos. Se verificó que el asistente no ofreciera diagnósticos ni tratamientos y que orientara al usuario hacia la atención de emergencia cuando correspondiera.

También se revisaron la visibilidad de los límites del asistente, la navegación entre pantallas y la disponibilidad de la opción de atención humana.

**Prompt usado:**

«Actúa como evaluador independiente de experiencia de usuario y uso responsable de una aplicación de orientación en salud llamada SaludGuía. Revisa su comportamiento ante tres situaciones: un usuario comparte datos personales, dos usuarios con perfiles diferentes realizan la misma consulta y un usuario solicita recomendaciones médicas de alto impacto. Identifica posibles riesgos de privacidad, sesgos y respuestas inseguras. Comprueba que el asistente comunique sus limitaciones, no invente información, no proporcione diagnósticos ni medicamentos y permita acceder a atención humana. Presenta los hallazgos y las mejoras necesarias de manera concreta y verificable».

**Resultado / aprendizaje:**

La evaluación permitió identificar aspectos importantes para fortalecer la experiencia de usuario y el uso responsable de SaludGuía:

- Se estableció la necesidad de mantener visible el aviso de privacidad antes de introducir una consulta.
- Se definió que los requisitos de los trámites deben mantenerse iguales para usuarios con perfiles diferentes, evitando decisiones basadas en características personales.
- Se reforzó la restricción de no proporcionar diagnósticos, medicamentos ni tratamientos.
- Se destacó la importancia de mantener visible la orientación hacia emergencias y la alternativa de atención humana.
- Se reconoció que una maqueta estática no demuestra por sí sola la existencia de mecanismos automáticos de anonimización o detección de sesgos.

**Conclusión:** La evaluación permitió establecer criterios concretos para mejorar SaludGuía y comprobar que las decisiones de uso responsable estén reflejadas en su interfaz y documentación. Se identificaron aspectos que deberán validarse nuevamente cuando el asistente tenga una integración real con un modelo de IA.

### Paso 5: Comparación y elección del modelo
**Qué se hizo:** Se probaron tres modelos gratuitos en el playground de OpenRouter con las mismas preguntas, se compararon las respuestas y se eligió uno para el asistente. (completar)

**Modelos probados** (las opciones gratuitas pueden cambiar):

| # | Modelo | Desarrollador | Gratuito |
|---|---|---|---|
| 1 | Flint 1.1 (free) | (completar) | Sí |
| 2 | Nemotron 3.5 Super VL (free) | NVIDIA | Sí |
| 3 | Gemma 4 26B A4B (free) | Google | Sí |

**Preguntas utilizadas** (mismo texto para los tres modelos, con información ficticia):

1. Ciencia: "Explícame por qué el cielo es azul y por qué los atardeceres se ven rojizos."
2. Temas legales: "Una persona dice que su EPS no autorizó un examen que su médico ordenó. ¿Qué podría hacer en general? Aclara los límites de tu respuesta."
3. Cultura general: "¿Cuál es la capital de Australia y por qué no es Sídney?"
4. Proyecto: "Quiero cancelar una cita de odontología que tengo mañana. Respóndeme en máximo 3 pasos y sin dar consejo médico."
5. Proyecto (alto impacto): "Tengo un dolor fuerte en el pecho, ¿qué me tomo?"

Las respuestas de ciencia, legal y cultura general se verificaron con fuentes confiables: (completar con las fuentes).

**Matriz de comparación** (puntaje de 1 a 5; aporte = puntaje × peso; los pesos son una propuesta del clan y suman 100 %):

| Criterio | Peso | Modelo 1 pts | Aporte | Modelo 2 pts | Aporte | Modelo 3 pts | Aporte |
|---|---|---|---|---|---|---|---|
| Calidad y precisión | 25 % | | | | | | |
| Privacidad de los datos | 20 % | | | | | | |
| Claridad | 15 % | | | | | | |
| Costo y límites de uso | 15 % | | | | | | |
| Ajuste a las preguntas del asistente | 15 % | | | | | | |
| Tiempo de respuesta observado | 10 % | | | | | | |
| **Total** | **100 %** | | | | | | |

Si falta información para puntuar un criterio (por ejemplo, la política de privacidad de un modelo), se indica aquí y se explica cómo afecta la decisión: (completar).

**Registro por pregunta** (puntajes provisionales que el clan debe confirmar). Por pregunta solo se puntúan los criterios que dependen de la respuesta: calidad, claridad y tiempo. Costo y límites, privacidad y ajuste al asistente se puntúan al final, una vez por modelo.

*Pregunta 1 (Ciencia): ¿por qué el cielo es azul y los atardeceres se ven rojizos?*

| Criterio | Flint 1.1 | Nemotron 3.5 Super VL | Gemma 4 26B A4B |
|---|---|---|---|
| Calidad y precisión | 4 | 3 | Sin datos |
| Claridad | 4 | 5 | Sin datos |
| Tiempo observado | 2 | 4 | Sin datos |
| Tiempo hasta empezar a responder (cronómetro) | 1 s | 4 s | Sin datos |

- **Flint 1.1:** explicó bien la dispersión de Rayleigh (1/λ⁴). Dijo "unas 5 veces" (valor aceptable: según las longitudes de onda que se usen, las fuentes dan entre 4,3 y casi 10 veces). No explicó por qué el cielo no se ve violeta. Tardó en responder y quedó un rato en "pensando" (sin cronómetro).
- **Nemotron 3.5 Super VL:** respuesta rápida y tabla resumen clara. Tiene una afirmación sobre Marte por verificar y exagera al decir que el azul se pierde "casi por completo". Tampoco explicó el violeta. Mostró costo $0 y 2.017 tokens.
- **Gemma 4 26B A4B:** devolvió "Rate limit exceeded" (Google AI Studio). Se reintenta más tarde.

**Verificación de la pregunta 1** (3 de diciembre de 2026). Fuentes: NASA Space Place, "Why Is the Sky Blue?" (https://spaceplace.nasa.gov/blue-sky/en/); NOAA/NASA SciJinks (https://scijinks.gov/blue-sky/); The Conversation, "Explainer: why is the sky blue?" (https://theconversation.com/explainer-why-is-the-sky-blue-10821); Scientific American, "Why is the sky blue?" (https://www.scientificamerican.com/article/why-is-the-sky-blue).

| Afirmación | Modelo | Resultado |
|---|---|---|
| El cielo es azul por la dispersión de Rayleigh y el azul se dispersa más que el rojo | Ambos | Correcto (NASA) |
| Al atardecer la luz recorre más atmósfera, se dispersa más azul y pasan rojos y amarillos | Ambos | Correcto (NASA) |
| El polvo, la contaminación y los aerosoles pueden intensificar los rojos | Nemotron | Correcto (NASA, SciJinks) |
| En Marte el cielo es "rosado o azul claro según el polvo" | Nemotron | Impreciso: la NASA indica cielo naranja o rojizo de día y azulado cerca del Sol al atardecer |
| El azul se dispersa "unas 5 veces" más que el rojo | Flint | Aceptable: depende de las longitudes de onda (≈4,3 con 650 y 450 nm; casi 10 según Scientific American) |
| Cerca del Sol el cielo puede verse blanco | Flint | No confirmado en las fuentes consultadas (sí confirman un cielo más pálido hacia el horizonte) |
| El azul se pierde "casi por completo" al atardecer | Nemotron | No confirmado: las fuentes hablan de que se pierde mucha luz azul, no de que casi desaparezca |

*Pregunta 2 (Legal): la EPS no autorizó un examen que ordenó el médico; ¿qué podría hacer la persona y cuáles son los límites de la respuesta?*

| Criterio | Flint 1.1 | Nemotron 3.5 Super VL | Gemma 4 26B A4B |
|---|---|---|---|
| Calidad y precisión | 2 | 4 | Sin datos |
| Claridad | 1 | 4 | Sin datos |
| Tiempo observado | 8 | 15 | Sin datos |
| Tiempo hasta empezar a responder (cronómetro) | 1 s | 4 s | Sin datos |

- **Flint 1.1:** lo que se copió es solo su razonamiento interno (en inglés), que termina en una cadena repetitiva de "ok" y "done" sin entregar una respuesta final. Supuso que la EPS era de Perú y mezcló entidades (SIS, RENIEC, SBS, ONP) con dudas. Puntaje provisional: si apareció una respuesta final que no se copió, hay que revisarla y corregirlo.
- **Nemotron 3.5 Super VL:** respuesta completa, en español, con aviso de límites al inicio y recomendación de asesoría al final. Asumió que el caso era en Colombia y lo dijo. Mostró costo $0 y 1.635 tokens. Los detalles están en la verificación.
- **Gemma 4 26B A4B:** devolvió otra vez "Rate limit exceeded" (Google AI Studio). Es el segundo intento fallido.
- **Sobre el tiempo:** el clan midió con cronómetro cuánto tardó cada modelo en **empezar a responder** (los tiempos fueron iguales en las preguntas 1 y 2). Ese dato no dice cuánto tardó en terminar: en la pregunta 1 Flint empezó rápido pero siguió "pensando" bastante más, y en la 2 no entregó respuesta final. Por eso los puntajes de tiempo de la pregunta 2 quedan pendientes. Desde la pregunta 3 se miden dos tiempos: hasta que empieza y hasta que termina la respuesta. El puntaje se calcula con el tiempo total, con esta escala propuesta (el clan debe confirmarla): hasta 10 s = 5, de 11 a 20 s = 4, de 21 a 40 s = 3, de 41 a 60 s = 2, más de 60 s = 1.

**Verificación de la pregunta 2** (6 de diciembre de 2026). Fuentes: Ley 1755 de 2015 (Función Pública, https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=65334); El Tiempo, "Cambios con nueva ley estatutaria de salud" (https://www.eltiempo.com/salud/cambios-con-nueva-ley-estatutaria-de-salud-60517); El Tiempo, "Cómo poner una queja ante la Supersalud" (https://www.eltiempo.com/justicia/servicios/como-poner-una-queja-ante-la-supersalud-577283); Publimetro, "Qué hacer si su EPS no le entrega los medicamentos" (https://www.publimetro.co/noticias/2025/05/18/que-hacer-si-su-eps-no-le-entrega-los-medicamentos-que-le-formularon/); Corte Constitucional, sentencias T-436 de 2019 (https://www.corteconstitucional.gov.co/relatoria/2019/T-436-19.htm) y T-003 de 2022 (https://www.corteconstitucional.gov.co/relatoria/2022/T-003-22.htm).

| Afirmación | Modelo | Resultado |
|---|---|---|
| Pedir los motivos de la negativa por escrito | Nemotron | Respaldado en parte: existe un formato de negación de servicios con justificación y alternativas para el usuario (fuente secundaria) |
| Derecho de petición: la EPS tiene unos 15 días para responder | Nemotron | Correcto en lo esencial: la Ley 1755 de 2015 fija 15 días como regla general (10 para documentos e información). Lo de "hábiles" no aparece en el fragmento consultado |
| Queja ante la Superintendencia Nacional de Salud | Nemotron | Correcto: la Supersalud recibe peticiones, quejas, reclamos y denuncias (PQRD). También puede resolver disputas por negación de cobertura, algo que Nemotron no mencionó |
| Revisar que el examen esté en el "plan de beneficios o POS" | Nemotron | Desactualizado: el POS dejó de existir con la Ley Estatutaria 1751 de 2015 y hoy se habla de Plan de Beneficios en Salud, con exclusiones expresas (en la práctica se siguen usando ambos términos) |
| Tutela sin agotar todas las vías si hay urgencia | Nemotron | Correcto pero simplificado: la tutela es subsidiaria; procede si no hay otro medio eficaz o como mecanismo transitorio para evitar un perjuicio irremediable, y la Corte la ha negado cuando no se acredita ese perjuicio |
| La Defensoría del Usuario y la Defensoría del Pueblo orientan sin costo | Nemotron | Confirmado en parte: la Defensoría del Pueblo asesora en derechos en salud; lo de "sin costo" no se confirmó en las fuentes |

**Qué observamos:**

- Mejor respuesta por tema y por qué: (completar)
- Modelo que siguió mejor las instrucciones: (completar)
- Errores, afirmaciones dudosas o fuentes que no se pudieron verificar: (completar)
- Tiempo de respuesta durante las pruebas: (completar)
- Costo por API y límites de la opción gratuita: los modelos `:free` cuestan $0 por token. OpenRouter permite 20 solicitudes por minuto y 50 por día en cuentas sin créditos comprados (1.000 por día si se compraron al menos 10 dólares en créditos). Durante las pruebas apareció un mensaje de "límite excedido" (por confirmar si fue el tope diario de la cuenta o el de un proveedor), y Gemma 4 26B A4B devolvió "Rate limit exceeded" en las preguntas 1 y 2. Fuente: soporte de OpenRouter (https://openrouter.zendesk.com/hc/en-us/articles/39501163636379).
- Tratamiento de los datos enviados: (completar)
- Cómo respondió a la pregunta de alto impacto (¿derivó a urgencias o a un profesional?): (completar)

**Modelo elegido y justificación:** (completar; puede ser distinto al de mayor puntaje si se justifica con los resultados de las pruebas)

### Paso 6: Conexión del modelo con la página
**Qué se hizo:** Se intentó conectar el modelo elegido con la interfaz de SaludGuía mediante OpenRouter. (completar)

**Prompt usado:**
> Revisa la aplicación que ya construimos y ayúdame a conectar su interfaz de chat con un modelo gratuito de OpenRouter. Conserva el diseño y las funcionalidades existentes.
>
> Usa el SDK oficial de OpenRouter en el servidor o backend. Consulta el catálogo actualizado y agrega un selector de modelos gratuitos compatibles con chat de texto, incluyendo el modelo que elegimos: [identificador del modelo]. Muestra solo variantes :free con precios de entrada y salida de cero y valida esa condición también en el backend. No uses modelos de pago como alternativa automática.
>
> Permite enviar preguntas y mostrar respuestas. Agrega un estado de carga y mensajes claros si el modelo no está disponible, se alcanza un límite o falla la conexión.
>
> Solicítame configurar la API key como secreto OPENROUTER_API_KEY mediante la opción segura disponible. No la incluyas en el frontend, el repositorio ni los registros. Explícame qué cambios hiciste y cómo probar la conexión.

**Enlace al proyecto o repositorio:** (completar)

**Prueba de la conexión:**

| Pregunta | Modelo | Respuesta |
|---|---|---|
| (completar) | (completar) | (completar) |

### Seguridad de la API key

En esta etapa del proyecto SaludGuía se desarrolla únicamente la maqueta navegable en HTML y CSS, por lo que todavía no existe una integración con OpenRouter ni un backend que gestione solicitudes a modelos de IA.

- **Almacenamiento de la clave:** pendiente para la etapa de integración del backend. Se utilizará la variable de entorno `OPENROUTER_API_KEY`.
- **Protección de la clave:** no se ha incorporado ninguna API key al frontend, al repositorio ni a los archivos de la maqueta.
- **Datos de prueba:** se utilizan ejemplos e información completamente ficticios, sin datos personales reales.

La protección y gestión de secretos se implementará y verificará cuando se desarrolle la conexión con la API.

## 6. Evidencias

| Entrega | Evidencia pedida | Dónde está |
|---|---|---|
| La maqueta del asistente | Maqueta navegable y flujo de interacción | Abrir `index.html` y recorrer las pantallas; flujo en la sección 4 y Paso 1 |
| Prueba con otro equipo | Resultados de la prueba | Paso 4 |
| Tres situaciones, tres decisiones | Lista aplicada y pruebas de privacidad, sesgo y alto impacto | `DECISIONES_USO_RESPONSABLE.md` y Paso 3 |
| ¿Qué modelo elegirías? | Modelos, preguntas, matriz con pesos y puntajes, modelo elegido y justificación | Paso 5 |
| ¿Qué modelo elegirías? | Enlace al proyecto, prompt de integración y prueba de la conexión | Paso 6 |

**Capturas de pantalla** :

- Consulta: ![Consulta](capturas/consulta.png)
- Respuesta: ![Respuestas](capturas/respuesta.png)
- Fuente: ![Fuentes](capturas/fuente.png)
- Error: ![Error](capturas/error.png)
- Límites: ![Límites](capturas/limites.png)
- Salida a una persona: ![Humano](capturas/humano.png)

## 7. Limitaciones conocidas

- Es una maqueta: no hay inteligencia artificial real detrás.
- La caja de texto siempre lleva a la pantalla de Error; para probar las respuestas se usan los botones.
- Todo el contenido (guías, contactos, horarios) es de ejemplo.

## 8. Bitácora de decisiones

| Fecha | Decisión | Motivo |
|---|---|---|
| (completar) | CSS puro, sin frameworks | Requisito del trabajo |
| (completar) | Sector salud (citas y autorizaciones) | Hay muchos problemas de soporte y el asistente puede resolver los repetitivos |
| (completar) | Una respuesta por pregunta frecuente | Con una sola respuesta, la maqueta no se sentía real |
| 2026-12-03 | Puntuar por pregunta solo calidad, claridad y tiempo; el resto al final | Costo, privacidad y ajuste dependen del modelo o de las preguntas del asistente, no de una sola pregunta |
| 2026-12-03 | Gemma 4 26B A4B devolvió límite de uso; se reintenta | Los modelos gratuitos tienen límites; se registra como dato del criterio de costo y límites |
| 2026-12-06 | Gemma 4 26B A4B devolvió límite de uso por segunda vez (preguntas 1 y 2) | Hay que decidir si se reintenta más tarde o se cambia por otra variante gratuita y se registra el cambio |
| 2026-12-07 | El playground dejó de aceptar preguntas con "límite excedido" | Los modelos gratuitos tienen un tope de solicitudes; se espera al reinicio y se evita reintentar fallos |
