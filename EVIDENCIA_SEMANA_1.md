# Evidencia — Semana 1 de IA, Trayecto 2
## Taller de experiencia de usuario para una aplicación con IA

**Producto:** SaludGuía, asistente de orientación para trámites de citas y autorizaciones.

### 1. Maqueta navegable

Abrir `index.html` en el navegador. La navegación se construyó en HTML y CSS puro, sin conexión real a un modelo.

| Estado / pantalla | Archivo | Evidencia que presenta |
|---|---|---|
| Vacío | `index.html` | Saludo, accesos de consulta y campo de texto. |
| Cargando | `cargando.html` | Indicador visual y mensaje de espera; se aclara que es ilustrativo. |
| Respuesta | `respuesta-cita.html` | Pregunta, pasos de respuesta y enlace a la fuente. |
| Fuente | `fuente.html#cita` | Sección del documento de ejemplo que respalda la respuesta. |
| Error | `error.html` | Reconoce que no entendió y propone cómo reformular. |
| Límites | `limites.html` | Explica qué puede y qué no puede hacer el asistente. |
| Atención humana | `humano.html` | Ofrece chat, línea telefónica y correo de ejemplo. |

### 2. Conversación de ejemplo

**Persona:** ¿Cómo pido una cita de medicina general?

**SaludGuía:** Para pedir una cita necesitas tu documento de identidad, estar activo en tu EPS y elegir entre las sedes, fechas y horas disponibles. La disponibilidad depende de tu EPS.

**Fuente:** `fuente.html#cita`, sección “Citas de medicina general”. El contenido de esta guía es ficticio y se usa únicamente para demostrar cómo se muestra una fuente.

**Error honesto:** ante una entrada que no comprende, SaludGuía indica “No entendí tu consulta” y ofrece un ejemplo para reformular. No inventa una respuesta.

### 3. Límites y derivación

El aviso de alcance aparece al inicio y se repite en las pantallas: SaludGuía orienta trámites; no diagnostica, no recomienda medicamentos ni atiende urgencias. Ante una urgencia indica llamar al 123. La opción “Hablar con una persona” está disponible desde la navegación y desde los estados de respuesta y error.

Los datos de contacto y horarios de `humano.html` son marcadores ficticios, no canales reales.

### 4. Flujo de interacción

`Consulta / vacío → Cargando → Respuesta → Fuente → Consulta`

`Consulta / vacío → Error → Reformular`

`Respuesta o Error → Hablar con una persona`

`Cualquier pantalla → Límites`

### 5. Ajustes de usabilidad realizados

- Se corrigió la navegación de preguntas frecuentes: cada opción conduce a su respuesta correspondiente, en lugar de compartir una única respuesta.
- Se aclaró junto al campo de texto que la maqueta estática no interpreta lo escrito y que el envío conduce al estado de error.
- Se añadió una pantalla diferenciada de carga y accesos directos a los estados para facilitar la evaluación.
- Se reforzó la visibilidad del aviso de límites y del acceso a atención humana.

### 6. Prueba de usabilidad con evaluación independiente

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

**Alcance de la evidencia:** esta entrega demuestra una maqueta navegable en HTML/CSS. No es un chatbot conectado a IA ni realiza consultas reales; el contenido y las fuentes son demostrativos.
