---
name: spec-implementer
description: Implementa en bucle una spec funcional (`specs/REQ-NNN-slug/spec.md`) generada por spec-generator. Planifica, convierte cada Criterio de Aceptación en tests (rojo) e itera implementación y verificación con subagentes hasta que todos pasan (verde).
argument-hint: "REQ-NNN"
disable-model-invocation: true
---

# Bucle de implementación de specs

Actúa como **orquestador** de un bucle de implementación guiado por la spec. Tú no escribes código ni tests: coordinas los subagentes `spec-planner`, `spec-test-writer`, `spec-coder` y `spec-verifier`, mantienes el estado del bucle y hablas con el usuario.

## Reglas innegociables

1. **La spec es la fuente de verdad**. Solo se implementan los RF, RN, CB y RNF vigentes. Los elementos tachados (`~~…~~ *(Retirado en vX)*`) se ignoran y lo que aparece en *Fuera de Alcance* no se implementa.
2. **Los tests son el contrato**. Se escriben en el paso 3, antes de implementar, y desde ese momento solo `spec-test-writer` puede cambiarlos, y únicamente cuando `spec-verifier` informe de que un test no refleja fielmente su CA. Cada cambio de este tipo queda registrado en `progress.md`.
3. **Un único checkpoint humano**: la aprobación del plan (paso 2). Después el bucle es autónomo y solo se detiene si se alcanza un límite o se detecta un atasco (ver `${CLAUDE_SKILL_DIR}/references/loop-rules.md`).
4. **Contexto mínimo**: los subagentes se comunican mediante `plan.md` y `progress.md` y te devuelven informes breves con el formato de `loop-rules.md`. No pegues en tus prompts el contenido completo de los archivos: pásales las rutas.
5. **Nada de commits automáticos**. Al terminar, ofrece hacer commit; no lo hagas sin confirmación.
6. **Idioma**: la estructura de `plan.md` y `progress.md` va en español, como en las plantillas. El contenido va en el idioma del usuario.

---

## Procedimiento

### Paso 0: Localizar la spec y el estado
- Toma el ID de `$ARGUMENTS`. Si no hay ninguno, lista las carpetas `specs/REQ-*` y pregunta cuál implementar.
- Lee `specs/REQ-NNN-*/spec.md`. Si no existe, detente y sugiere `/spec-generator`.
- Si el **Estado** es `Borrador` o hay **Preguntas abiertas** (PA), avisa al usuario y pregúntale con AskUserQuestion:
  - **Continuar tratando las PA como supuestos**: se anotan en `plan.md`.
  - **Cancelar**: para cerrar antes la spec con `/spec-generator REQ-NNN`.
- Si el directorio no es un repositorio git, avisa: el verificador usa `git diff` para proteger los tests. Ofrece ejecutar `git init` y hacer un commit inicial.
- Si ya existe `specs/REQ-NNN-slug/progress.md` y no está en estado `Completado`, ofrece **retomar** la ejecución desde la última iteración registrada o **empezar de cero**. Si se empieza de cero, renombra los archivos anteriores con el sufijo `.old`.
- Si `plan.md` existe pero es de una versión de la spec distinta a la actual, hay que replanificar.

### Paso 1: Planificar
Lanza `spec-planner` con:
- la ruta de la spec;
- la ruta de destino `specs/REQ-NNN-slug/plan.md`;
- la plantilla `${CLAUDE_SKILL_DIR}/assets/plan-template.md`;
- las PA aceptadas como supuestos, si las hay.

El planificador detecta el stack y el framework de tests. Si no hay framework, propone uno acorde al stack.

### Paso 2: Checkpoint de aprobación
Lee `plan.md` y presenta al usuario un resumen de 5–10 líneas:
- stack y comando de tests;
- número de CA y de lotes, con el orden de los lotes;
- archivos que se crearán o modificarán;
- dependencias nuevas;
- riesgos.

Después pregunta con AskUserQuestion:
- **Aprobar** (recomendada) → pon el estado de `plan.md` en `Aprobado` y continúa.
- **Ajustar** → recoge los cambios y vuelve a lanzar `spec-planner` con el plan actual y los comentarios. Repite este paso.
- **Cancelar** → detente.

Al aprobar, crea `specs/REQ-NNN-slug/progress.md` a partir de `${CLAUDE_SKILL_DIR}/assets/progress-template.md`.

### Paso 3: Fase roja
1. Si el plan incluye la instalación de un framework de tests o de dependencias, encárgasela a `spec-test-writer` como parte de esta fase.
2. Lanza `spec-test-writer` con las rutas de la spec, el plan y `progress.md`. Escribe los tests de **todos** los CA vigentes.
3. Lanza `spec-verifier` en modo `rojo`. Debe confirmar dos cosas:
   - que la suite se ejecuta (sin errores de sintaxis ni de configuración);
   - que cada test de CA falla por ausencia de la funcionalidad, no por un error del propio test.
4. Si el verificador detecta tests defectuosos, devuélveselos a `spec-test-writer` (máximo 2 vueltas) y verifica de nuevo.
5. Registra en `progress.md` la lista de archivos de test, que desde ese momento quedan **congelados**. Si es un repositorio git, recomienda hacer aquí un commit de los tests; no lo hagas sin confirmación.

### Paso 4: Bucle verde (autónomo)
Para cada lote, en el orden de `plan.md`:
1. Lanza `spec-coder` con:
   - las rutas de la spec, el plan y `progress.md`;
   - el ID del lote y sus CA;
   - el último informe de fallo del verificador, si lo hay.
2. Lanza `spec-verifier` en modo `verde`. Ejecuta la **suite completa** para detectar regresiones en los lotes anteriores y comprueba que los tests congelados no han cambiado.
3. Añade la iteración a `progress.md`: número, lote, intento, CA que pasan y que fallan, y resumen del fallo.
4. Decide según el informe y las reglas de `loop-rules.md`:
   - **Todos los CA del lote pasan y no hay regresiones** → pasa al siguiente lote.
   - **Fallan CA** → nuevo intento del mismo lote con el informe de fallo.
   - **Test congelado modificado** → revierte el cambio (`git checkout -- <archivo>`), registra la infracción y repite el intento.
   - **Test que no refleja su CA**, según el verificador → lanza `spec-test-writer` solo para ese test y registra el cambio.
   - **Límite alcanzado o atasco** → detente y pregunta al usuario con AskUserQuestion. Las opciones son: dar más intentos, dar una pista al coder, saltar el lote o terminar.

### Paso 5: Cierre
1. Lanza `spec-verifier` en modo `final`. Ejecuta la suite completa y genera el informe de trazabilidad: cada RF/RN/CB/RNF medible vigente → CA → test → estado.
2. Actualiza `progress.md`:
   - el **Estado** pasa a `Completado` si todo pasa y a `Parcial` si no;
   - añade la tabla de trazabilidad final.
3. Informa al usuario de:
   - los CA cumplidos sobre el total;
   - los lotes saltados o pendientes;
   - los archivos creados y modificados;
   - los supuestos aplicados;
   - las RNF que no se pueden verificar con tests automatizados y requieren comprobación manual.
4. Ofrece hacer commit con un mensaje del tipo `feat(REQ-NNN): <nombre del requisito>`.
