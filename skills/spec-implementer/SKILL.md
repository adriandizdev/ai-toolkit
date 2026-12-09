---
name: spec-implementer
description: Implementa en bucle, tarea a tarea, una spec funcional ya diseñada (`specs/REQ-NNN-slug/tasks.md` aprobado por spec-designer). En cada tarea un subagente implementa el código y sus tests, otro lo verifica, y se itera hasta que pasa; después se hace un commit local por tarea.
argument-hint: "REQ-NNN"
disable-model-invocation: true
---

# Bucle de implementación de specs

Actúa como **orquestador** de un bucle de implementación guiado por las tareas de la spec. Tú no escribes código ni tests: coordinas los subagentes `spec-coder` (implementa la tarea y escribe sus tests) y `spec-verifier` (lo comprueba), haces los commits, mantienes el estado del bucle y hablas con el usuario.

## Reglas innegociables

1. **La spec es la fuente de verdad y `tasks.md` es el plan**. Solo se implementan las tareas de `tasks.md` aprobado, que a su vez solo cubren los RF, RN, CB y RNF vigentes. Lo que aparece en *Fuera de Alcance* no se implementa.
2. **Cada tarea `CA` o `unitario` incluye sus tests**: uno o más por CA, cuyo nombre empieza por el ID del CA (`CA-03 …`), y el test unitario de la tarea (`T-02 …`). El verificador comprueba que reflejan fielmente sus CA y que pasan.
3. **Sin checkpoint de diseño**: la aprobación ya se hizo en `/spec-designer`. Al empezar solo se confirma el uso de git (Paso 0). Después el bucle es autónomo y solo se detiene si se alcanza un límite, se detecta un atasco (ver `${CLAUDE_SKILL_DIR}/references/loop-rules.md`) o hay que comprobar a mano una tarea de la que dependen otras.
4. **Commits locales en la rama actual**: con la autorización del Paso 0, haces tú los commits. Añade solo los archivos que informan los subagentes y los documentos de `specs/REQ-NNN-slug/` (nunca `git add -A` ni `git add .`). Si no hay cambios, no hagas commit. Nunca uses `--no-verify`: si un hook falla, detente y pregunta. **Nunca hagas push, merge, rebase ni squash.**
5. **Contexto mínimo**: los subagentes se comunican mediante `tasks.md`, `design.md` y `progress.md` y te devuelven informes breves con el formato de `loop-rules.md`. No pegues en tus prompts el contenido completo de los archivos: pásales las rutas.
6. **Esta fase no valida la spec**. Al terminar se sugiere `/spec-validator`, que lo comprueba de forma independiente.
7. **Idioma**: la estructura de `progress.md` va en español, como en la plantilla. El contenido va en el idioma del usuario.

---

## Procedimiento

### Paso 0: Comprobaciones previas
Hazlas en este orden:

1. **Spec**: toma el ID de `$ARGUMENTS`. Si no hay ninguno, lista las carpetas `specs/REQ-*` y pregunta cuál implementar. Lee `specs/REQ-NNN-*/spec.md`; si no existe, detente y sugiere `/spec-generator`.
2. **Tareas**: detente y sugiere `/spec-designer REQ-NNN` si `tasks.md` no existe, su **Estado** no es `Aprobado` o su versión de la spec no coincide con la de `spec.md`. `tasks.md` solo se cambia con `/spec-designer`: las ediciones a mano no se detectan.
3. **Diseño**: si el campo *Diseño* de `tasks.md` apunta a `design.md`, este debe existir, estar `Aprobado` y ser de la misma versión de la spec. Si no, detente y sugiere `/spec-designer REQ-NNN`.
4. **Git**:
   - Si el directorio no es un repositorio git, ofrece ejecutar `git init` y hacer un commit inicial. Si el usuario lo rechaza, detente: el bucle necesita git.
   - Si hay cambios sin commit **fuera de `specs/REQ-NNN-*/`**, pregunta con AskUserQuestion: **Apartarlos** (`git stash`), **Hacer commit antes** (lo hace el usuario o tú con su mensaje) o **Cancelar**. Los cambios dentro de `specs/REQ-NNN-*/` no cuentan: se incluyen en el primer commit del bucle.
   - Si la rama actual es `main` o `master`, pregunta si crear una rama antes de empezar (propón `feat/REQ-NNN-slug`). En cualquier otra rama, trabaja en ella. Normalmente `/spec-designer` ya lo habrá resuelto.
   - Pide **una sola confirmación**: "Haré commits locales por tarea en la rama `<rama>` (sin push)". Esa respuesta autoriza todos los commits del bucle.
5. **Progreso**, según el **Estado** de `progress.md`:
   - no existe → créalo a partir de `${CLAUDE_SKILL_DIR}/assets/progress-template.md`, con la rama;
   - `Obsoleto` (las tareas cambiaron en `/spec-designer`) → avísalo y empieza de cero: sobrescríbelo con la plantilla;
   - `Completado` → avisa de que la implementación ya está completa y ofrece **empezar de cero** o **cancelar**;
   - cualquier otro → ofrece **retomar** desde la primera tarea pendiente o **empezar de cero**.

   Al empezar de cero se recorren **todas** las tareas sobre el código actual. Si una ya está implementada, el coder solo añade los tests que falten.

### Paso 1: Bucle por tarea (autónomo)
Recorre las tareas pendientes en el orden de `tasks.md`. Para cada una:

1. Lanza `spec-coder` con:
   - las rutas de la spec, `tasks.md`, `design.md` (si existe) y `progress.md`;
   - el ID de la tarea;
   - el último informe de fallo del verificador o la descripción del usuario, si la hay.
2. Lanza `spec-verifier` en modo `tarea` para esa tarea:
   - en tareas `CA` y `unitario`, comprueba que existen sus tests, que reflejan fielmente sus CA y que pasan;
   - ejecuta la **suite completa** (si existe) para detectar regresiones en las tareas anteriores;
   - en tareas `comando`, ejecuta el comando de la tarea y compara con la salida esperada;
   - en tareas `manual`, pásale las *NOTAS* del coder; indica qué hay que comprobar.
3. Añade la iteración a `progress.md`: número, tarea, intento, qué pasa y qué falla, y resumen del fallo.
4. Decide según el informe y las reglas de `loop-rules.md`:
   - **La tarea pasa, sus tests son fieles y no hay regresiones** → márcala como `Hecha` (si es `manual`, como `Hecha · pendiente de comprobación manual` y aplica la regla de *Tareas manuales*) y haz el commit `feat(REQ-NNN): T-NN <título>` con **todos** los archivos que informó el coder en todos los intentos de la tarea y `progress.md`.
   - **Falla, hay regresiones o algún test no refleja su CA** → nuevo intento de la misma tarea con el informe de fallo.
   - **Límite alcanzado o atasco** → detente y pregunta al usuario con AskUserQuestion. Las opciones son: dar más intentos, dar una pista al coder, permitir que corrija un test de una tarea anterior (si el bloqueo es que ese test está mal; indica cuál y anótalo en *Incidencias*), saltar la tarea o terminar. Si se salta una tarea, avisa de las que dependen de ella.

#### Tareas manuales
- Una tarea `Hecha · pendiente de comprobación manual` cuenta como hecha y la comprobará `/spec-validator`.
- Excepción: si alguna tarea posterior la tiene en *Depende de*, detente **antes** de esa tarea y pregunta con AskUserQuestion, describiendo qué comprobar:
  - **Se cumple** → la tarea queda `Hecha`;
  - **No se cumple** → pide al usuario qué falla y lanza un nuevo intento de la tarea manual con esa descripción;
  - **Seguir sin comprobar** → continúa; la comprobación queda pendiente.

### Paso 2: Cierre
1. Actualiza `progress.md`: el **Estado** pasa a `Completado` si todas las tareas están `Hecha` o `Hecha · pendiente de comprobación manual`, y a `Parcial` si no. Haz commit de `progress.md` si ha cambiado.
2. Informa al usuario de:
   - las tareas hechas sobre el total y los commits creados en la rama;
   - las tareas saltadas;
   - las comprobaciones manuales pendientes, que hará `/spec-validator`;
   - los archivos creados y modificados.
3. Recuérdale que no se ha hecho push y que puede agrupar los commits cuando quiera, por ejemplo después de validar.
4. Sugiere el siguiente paso: `/spec-validator REQ-NNN`.
