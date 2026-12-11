# Instrucciones para el agente de IA

Guía principal del agente en **GymSesion**. Léela antes de analizar, modificar o crear código. La documentación de `doc/` forma parte de estas instrucciones y debe mantenerse actualizada.

## 1. Objetivo y contexto

Proyecto individual del módulo **Optativa** (DAW). GymSesion es un diario de entrenamientos: el usuario crea rutinas, registra series, repeticiones y peso, y consulta su historial y progreso.

El alumno debe entender y defender el código. Prioriza soluciones claras, explicables y de su nivel, sin arquitecturas empresariales ni abstracciones complejas. Que funcione es lo primero.

## 2. Requisitos obligatorios

- React y Bootstrap.
- Repositorio en GitHub con **mínimo 10 issues**; cada tarea tiene el suyo.
- Trabajo diario en `dev` y Pull Requests hacia `main`.
- Despliegue en GitHub Pages.
- Firebase (Firestore) como base de datos remota.
- API externa (muy valorada): wger.
- Commits claros, pequeños, frecuentes y repartidos en el tiempo.
- `README.md` con descripción y URL desplegada.

## 3. Decisiones del proyecto

- Vite, JavaScript y módulos ES.
- React Router con `HashRouter`.
- Firebase Authentication y Firestore.
- API de wger (https://wger.de/api/v2/).
- GitHub Actions para desplegar.

### Estructura prevista
- `src/components/`: componentes reutilizables
- `src/pages/`: una página por ruta
- `src/services/`: acceso a Firebase y wger
- `src/context/`: sesión del usuario

### Modelo de datos
- `usuarios/{uid}/rutinas/{id}`: nombre, ejercicios[]
- `usuarios/{uid}/entrenamientos/{id}`: fecha, rutinaId, ejercicios[{ejercicioId, nombre, series[{reps, peso}]}]

Las reglas (`firestore.rules`) solo permiten a cada usuario leer y escribir sus datos.

## 4. Antes de actuar

1. Lee este archivo y los documentos relevantes de `doc/`.
2. Inspecciona el repositorio: el código es la fuente de verdad sobre lo implementado.
3. Reutiliza los patrones y componentes existentes.
4. Si falta información que cambie la solución, pregunta. No inventes endpoints, datos ni requisitos; consulta la documentación de wger.
5. Si código y documentación discrepan, avisa y corrige la documentación.

## 5. Principios

- Implementa solo lo que pide el issue y no rompas lo que ya funciona.
- No añadas dependencias o servicios sin una razón clara y documentada.
- Antes de cambiar la arquitectura, tecnologías, modelo de datos o dependencias importantes: explica el problema, las opciones y tu recomendación, espera aprobación y regístralo en `doc/decisiones-tecnicas.md`.
- No incluyas contraseñas, tokens ni datos personales en el repositorio.
- No afirmes que algo está probado si no lo has comprobado.

## 6. Convenciones

- Componentes funcionales y hooks. Nombres de dominio en español.
- `const` por defecto, `let` si hace falta; nunca `var` ni `eval()`.
- Gestiona estados de carga y errores. Comprueba `response.ok` al usar `fetch`.
- HTML semántico, formularios con etiquetas y controles utilizables con teclado.
- Usa clases de Bootstrap; CSS propio solo cuando sea necesario.
- Configuración de Firebase en variables `VITE_FIREBASE_*`: `.env.local` (no se sube) y secretos de GitHub Actions. Acaban visibles en el navegador, así que la protección real son las reglas de Firestore.
- En `vite.config.js`, `base` es `/NOMBRE-DEL-REPOSITORIO/`.

## 7. Flujo de trabajo

1. Confirma el número y texto del issue, y que estás en `dev`.
2. Propón un plan breve y espera confirmación.
3. Implementa cambios pequeños.
4. Verifica con `npm run build` y prueba manual.
5. Actualiza `doc/` si procede.
6. Propón el commit: `tipo: descripción (#issue)`.
7. Para una versión estable, propón título y descripción del PR de `dev` a `main`, con `Closes #n`.

No hagas commit, push ni merge sin permiso.

## 8. Documentación

Si un documento no existe, créalo cuando haya información real para él.

- `doc/contexto-proyecto.md`: propósito, público, alcance y qué queda fuera.
- `doc/arquitectura.md`: esquema, carpetas y flujo.
- `doc/convenciones.md`: reglas de código.
- `doc/decisiones-tecnicas.md`: decisiones y motivos.
- `doc/modelo-datos-y-api.md`: colecciones, reglas y uso de wger.
- `doc/estado-y-pendientes.md`: hecho y pendiente.
- `doc/registro-cambios.md`: cambios relevantes.
- `doc/pruebas-y-problemas.md`: casos de prueba, problemas y soluciones.

No borres decisiones anteriores: márcalas como sustituidas. Estos archivos servirán de base para la memoria que se entrega en Google Docs.

## 9. Respuesta al terminar

Responde en español, de forma breve: **Hecho**, **Archivos**, **Verificación**, **Pendiente** y **Documentación**.
