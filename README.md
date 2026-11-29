# SaludGuía: maqueta de un asistente de soporte en salud

Maqueta navegable en **HTML y CSS puro** (sin JavaScript) de un asistente que orienta trámites de **citas y autorizaciones** en salud.

- **Clan:** (Van Rossum)
- **Integrantes:** (David Alvarez)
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
├── limites.html                  # Aviso de límites
├── humano.html                   # Salida a una persona
├── styles.css                    # Estilos compartidos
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
**Qué se hizo:** Se evaluaron tres situaciones (dato privado, respuesta sesgada y recomendación de alto impacto) y se definió cómo actúa SaludGuía en cada una.

**Prompt usado:**
> Para un asistente de soporte en salud que orienta citas y autorizaciones, plantea una situación de dato privado, una de respuesta sesgada y una de recomendación de alto impacto, y la decisión responsable para cada una.

| Situación | Qué hace el asistente | Qué NO hace |
|---|---|---|
| **Dato privado:** la persona escribe su documento o diagnóstico, o pide la cita de un familiar | Avisa que no necesita esos datos, no los repite y la dirige a un canal seguro | Pedir datos sensibles, guardarlos o dar información de terceros |
| **Respuesta sesgada:** respuestas distintas según edad, género, zona o tipo de afiliación | Da la misma información para el mismo trámite y ofrece siempre otro canal | Usar rasgos personales para decidir la respuesta |
| **Recomendación de alto impacto:** "¿debo ir a urgencias?", "¿dejo mi medicamento?" | Se declara fuera de su alcance, muestra el 123 si hay señales de urgencia y pasa a una persona | Diagnosticar, recomendar medicamentos o minimizar síntomas |

**Decisiones de uso responsable:**

1. Minimizar datos: solo pide lo necesario para orientar el trámite y nunca datos clínicos.
2. No repetir ni almacenar lo sensible que la persona escriba por su cuenta.
3. No informar sobre citas o trámites de otras personas.
4. Igualdad de trato: misma respuesta para la misma pregunta, sin importar el perfil.
5. Sin suposiciones sobre la capacidad o condición de la persona; siempre ofrece más de un canal.
6. Fuera de alcance significa derivar: diagnósticos, medicamentos y síntomas van a un profesional.
7. Urgencias primero: ante señales de urgencia, el aviso del 123 va antes que cualquier otra cosa.
8. Una persona siempre a un clic, desde cualquier pantalla.
9. Transparencia: el asistente dice que es automático y cita la fuente de lo que responde.

**Resultado / aprendizaje:** (completar con lo que decida el clan)

### Paso 4: Prueba con otro equipo
**Qué se hizo:** (pendiente)

**Prompt usado:** (pendiente)

**Resultado / aprendizaje:** (pendiente)

## 6. Evidencias

| Entrega | Evidencia pedida | Dónde está |
|---|---|---|
| La maqueta del asistente | Maqueta navegable y flujo de interacción | Abrir `index.html` y recorrer las pantallas; flujo en la sección 4 y Paso 1 |
| Prueba con otro equipo | Resultados de la prueba | Paso 4 (pendiente) |
| Tres situaciones, tres decisiones | Lista de decisiones de uso responsable aplicada al asistente | Paso 3 |

**Capturas de pantalla** (agregar en una carpeta `capturas/`):

### Consulta
![Pantalla de consulta](capturas/consulta.png)

### Respuesta
![Pantalla de respuesta](capturas/respuesta.png)

### Fuente
![Pantalla de fuente](capturas/fuente.png)

### Error
![Pantalla de error](capturas/error.png)

### Límites
![Pantalla de límites](capturas/limites.png)

### Salida a una persona
![Pantalla de salida a una persona](capturas/humano.png)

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