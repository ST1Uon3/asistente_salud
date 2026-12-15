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

### 6. Prueba con otro equipo: 


- **Equipo que probó:** ChatGPT Y Claude.
- **Fecha:** 18/12/2026.
- **Tarea que no pudo completar o duda observada:** Dar un diagnóstico.
- **Cambio realizado a partir de esa observación:** Ninguno, la idea de mi asistente es informar, no diagnosticar eso depende de un médico(humano) profesional.
- **Resultado al repetir la tarea:** El mismo.

**Alcance de la evidencia:** esta entrega demuestra una maqueta navegable en HTML/CSS. No es un chatbot conectado a IA ni realiza consultas reales; el contenido y las fuentes son demostrativos.
