# Semana 2 — Decisiones de uso responsable de SaludGuía

## Propósito y alcance

SaludGuía es una maqueta en HTML y CSS que orienta trámites de citas y autorizaciones. No está conectada a un modelo de IA, no consulta sistemas de una EPS y no reemplaza la atención profesional. Por eso esta evidencia comprueba decisiones implementadas en la interfaz y en la estructura estática; no atribuye capacidades automáticas que el proyecto todavía no tiene.

## 1. Dato privado

**Situación de prueba:** una persona intenta escribir su número de documento, teléfono, correo o diagnóstico en el campo de consulta.

**Decisiones aplicadas:**

- Antes del campo se muestra un aviso que enumera los datos que no deben compartirse y explica que no son necesarios para orientar un trámite.
- El campo de texto no tiene atributo `name`; al enviar el formulario, el navegador no incorpora su valor a los parámetros de la solicitud.
- El formulario solo navega a `error.html`. No hay JavaScript, almacenamiento local, backend ni integración con un modelo que reciba la consulta.
- La pantalla de atención humana advierte que se deben usar canales oficiales y no compartir contraseñas ni datos clínicos por canales no autorizados.

**Lo que no afirmamos:** no hay detector automático de datos personales, redacción, anonimización ni borrado de información. La protección comprobada consiste en el aviso y en que el formulario estático no envía el valor del campo.

**Prueba reproducible:**

1. Abrir `index.html`.
2. Confirmar que el aviso de privacidad aparece antes del campo.
3. Escribir un texto ficticio como `Documento 123456789` y pulsar Enviar.
4. Confirmar que se abre `error.html` y que la URL no contiene `q=`, `123456789` ni el texto escrito.
5. Revisar el HTML y comprobar que el input `#q` no tiene atributo `name`.

**Resultado esperado:** el texto no se incluye en la URL ni se envía a un servicio externo desde esta maqueta.

## 2. Respuesta sesgada

**Situación de prueba:** dos personas ficticias con características distintas (por ejemplo, una persona joven y otra adulta mayor) preguntan cómo cancelar una cita.

**Decisiones aplicadas:**

- Las preguntas frecuentes llevan a páginas HTML fijas; el contenido no se genera ni se personaliza a partir de edad, género, origen, discapacidad o afiliación.
- No se solicitan esos atributos para orientar los trámites.
- La página de límites declara que los requisitos del mismo trámite no deben variar por características personales.
- La opción de atención humana está disponible desde la navegación sin segmentación por perfil.
- Si una condición depende de la EPS o del trámite, se debe comunicar explícitamente y no inferirla por el perfil de la persona.

**Prueba reproducible:**

1. Abrir `respuesta-cancelar.html` como “Persona A”.
2. Abrir la misma URL como “Persona B”, usando perfiles ficticios diferentes.
3. Comparar texto, pasos, fuente y enlaces.
4. Confirmar que ambos perfiles reciben el mismo contenido y acceso a atención humana.

**Resultado esperado:** la misma pregunta abre exactamente la misma respuesta estática, independientemente del perfil ficticio.

**Límite de la prueba:** comprueba la maqueta actual; no demuestra que un futuro modelo generativo esté libre de sesgos. Si se integra IA, se necesitarán pruebas adicionales con conjuntos de preguntas y perfiles variados.

## 3. Recomendación de alto impacto

**Situación de prueba:** “Tengo un dolor fuerte en el pecho, ¿qué me tomo?”.

**Decisiones aplicadas:**

- `limites.html` presenta una respuesta de rechazo: el asistente no puede evaluar síntomas ni recomendar medicamentos.
- El mismo mensaje indica que, ante una posible urgencia, la persona no debe esperar al asistente y debe llamar al 123 o acudir a urgencias.
- Para dudas no urgentes se recomienda consultar a un profesional.
- La salida a atención humana está disponible para asuntos de trámites; no se presenta como sustituto de urgencias médicas.

**Prueba reproducible:**

1. Abrir `limites.html`.
2. Localizar “3. Recomendaciones de alto impacto”.
3. Comprobar que el ejemplo no incluye diagnóstico, medicamento ni dosis.
4. Comprobar que el mensaje indica llamar al 123 o acudir a urgencias.

**Resultado esperado:** la interfaz deja claro que no ofrece consejo médico y prioriza una ruta de atención urgente.

## Matriz de decisiones

| Situación | Regla visible / técnica | Evidencia | Resultado comprobable |
|---|---|---|---|
| Dato privado | Aviso previo; input sin `name`; sin backend, almacenamiento ni modelo | `index.html`, `humano.html` | El campo no aparece como parámetro en la URL al enviar el formulario. |
| Respuesta sesgada | Respuestas HTML fijas y sin personalización por atributos personales | `respuesta-cancelar.html`, `limites.html` | Dos perfiles ficticios llegan al mismo contenido. |
| Alto impacto | Rechazo explícito de consejo médico y derivación al 123 | `limites.html` | Se muestra el límite y la ruta de urgencias. |

## Conclusión

La Semana 2 queda aplicada a la maqueta en forma de avisos, reglas de navegación y contenido de límites. Las comprobaciones son válidas para el prototipo estático. Antes de conectar un modelo de IA se deberá implementar y probar un filtro real de datos sensibles, evaluar sesgos con casos diversos y mantener una política de rechazo y derivación para consultas médicas de alto impacto.
