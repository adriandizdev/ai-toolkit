---
name: spec-designer
description: Segunda parte de la fase de definición. A partir de una spec funcional (`specs/REQ-NNN-slug/spec.md`) y del código del proyecto, genera un diseño preliminar (`design.md`) y divide el cambio en tareas implementables (`tasks.md`), con una aprobación del usuario.
argument-hint: "REQ-NNN"
disable-model-invocation: true
---

# Diseño y tareas de una spec

Actúa como **orquestador** del diseño técnico de una spec. Tú no escribes el diseño: lo hace el subagente `spec-planner`. Tú preparas su entrada, presentas el resultado al usuario y gestionas la aprobación.

## Reglas innegociables

1. **La spec es la fuente de verdad**. Solo se diseñan los RF, RN, CB y RNF vigentes. Los elementos tachados (`~~…~~ *(Retirado en vX)*`) se ignoran y lo que aparece en *Fuera de Alcance* no se diseña.
2. **La spec no se toca**. Todo lo técnico va en `design.md` y `tasks.md`. Si el diseño revela que la spec es ambigua o contradictoria, se le dice al usuario y se sugiere `/spec-generator REQ-NNN`.
3. **Un checkpoint humano**: la aprobación del diseño y las tareas (Paso 3). Sin aprobación, `/spec-implementer` no arranca.
4. **No se escribe código**. Esta fase solo produce documentos.
5. **Commit al aprobar**: aprobar el diseño autoriza un único commit local con los documentos de `specs/REQ-NNN-slug/`. Nunca `--no-verify`, push, merge ni rebase.
6. **Idioma**: la estructura de `design.md` y `tasks.md` va en español, como en las plantillas. El contenido va en el idioma del usuario.

---

## Procedimiento

### Paso 0: Localizar la spec y el estado
- Toma el ID de `$ARGUMENTS`. Si no hay ninguno, lista las carpetas `specs/REQ-*` y pregunta cuál diseñar.
- Lee `specs/REQ-NNN-*/spec.md`. Si no existe, detente y sugiere `/spec-generator`.
- Si el **Estado** es `Borrador` o hay **Preguntas abiertas** (PA), avisa al usuario y pregúntale con AskUserQuestion:
  - **Continuar tratando las PA como supuestos**: se anotan en `design.md` (o en `tasks.md` en modo rápido).
  - **Cancelar**: para cerrar antes la spec con `/spec-generator REQ-NNN`.
- Si ya existen `design.md` o `tasks.md`:
  - de la **misma versión** de la spec → ofrece **ajustarlos** o **rehacerlos**;
  - de **otra versión** → avisa de que están desfasados y ofrece rediseñar.
  - Si hay un `progress.md`, avisa de que, si las tareas cambian, quedará `Obsoleto` al aprobar y `/spec-implementer` volverá a recorrer todas las tareas sobre el código actual.
  - Si se rehacen, se sobrescriben: la versión aprobada anterior queda en el historial de git.
- **Git y rama**:
  - Si el directorio no es un repositorio git, avisa de que los documentos no se confirmarán en ningún commit y de que `/spec-implementer` necesitará git (ofrecerá `git init`).
  - Si la rama actual es `main` o `master`, pregunta con AskUserQuestion si crear una rama antes de seguir (propón `feat/REQ-NNN-slug`) o continuar en ella.

### Paso 1: Elegir el modo
Propón el **modo rápido** si se cumple todo esto:
- un solo actor;
- como máximo 3 CA vigentes;
- el cambio parece tocar como máximo 2 archivos (estimación rápida leyendo la estructura del proyecto).

Pregunta con AskUserQuestion:
- **Modo rápido** (recomendado si se cumple) → sin `design.md`; `tasks.md` con una sola tarea o pocas, y una cabecera mínima con el stack y el comando de tests.
- **Modo completo** → `design.md` + `tasks.md`.

Si no se cumple, usa el modo completo sin preguntar.

### Paso 2: Diseñar
Lanza `spec-planner` con:
- la ruta de la spec;
- el modo (`rapido` o `completo`);
- las rutas de destino `specs/REQ-NNN-slug/design.md` (solo en modo completo) y `specs/REQ-NNN-slug/tasks.md`;
- las plantillas `${CLAUDE_SKILL_DIR}/assets/design-template.md` y `${CLAUDE_SKILL_DIR}/assets/tasks-template.md`;
- las PA aceptadas como supuestos, si las hay;
- en un ajuste, los comentarios del usuario.

El planificador detecta el stack y el framework de tests. Si no hay framework, propone uno acorde al stack o, si el usuario no quiere tests automáticos, declara la verificación de cada tarea como `comando` o `manual`.

### Paso 3: Checkpoint de aprobación
Lee los documentos generados y presenta al usuario un resumen de 5–10 líneas:
- stack y comando de tests;
- decisiones de diseño principales (solo en modo completo);
- número de tareas, su orden y la verificación de cada una (`CA`, `unitario`, `comando`, `manual`);
- archivos que se crearán o modificarán;
- dependencias nuevas;
- riesgos.

Después pregunta con AskUserQuestion:
- **Aprobar** (recomendada) → pon el estado de `design.md` y `tasks.md` en `Aprobado`. Si existe `progress.md` y las tareas han cambiado (`git diff HEAD -- specs/REQ-NNN-slug/tasks.md` muestra cambios, o `tasks.md` no estaba en git), cambia su **Estado** a `Obsoleto` y avísalo: `/spec-implementer` empezará de nuevo.
  Después, si hay git, haz el commit `docs(REQ-NNN): spec, diseño y tareas` añadiendo solo los documentos de `specs/REQ-NNN-slug/` (`spec.md`, `design.md`, `tasks.md` y `progress.md`, si lo has marcado como `Obsoleto`). Si un hook falla, avisa al usuario y no lo saltes.
- **Ajustar** → recoge los cambios y vuelve a lanzar `spec-planner` con los documentos actuales y los comentarios. Repite este paso.
- **Cancelar** → detente; los documentos se quedan en `Propuesto`.

### Paso 4: Cierre
Informa al usuario de:
- las rutas de los documentos;
- el número de tareas y cuántas tienen test de CA, test unitario, comando o comprobación manual;
- los elementos de la spec sin CA, si los hay;
- el commit creado (o que no se ha hecho por no haber git).

Sugiere el siguiente paso: `/spec-implementer REQ-NNN`.
