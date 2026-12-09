---
name: spec-validator
description: Valida de forma independiente que el código actual cumple una spec funcional (`specs/REQ-NNN-slug/spec.md`). Funciona con implementaciones de spec-implementer o hechas a mano; genera validation.md con la trazabilidad spec → CA → evidencia y, si algo falla, indica cómo corregir cada fallo o si hay que redefinir la spec.
argument-hint: "REQ-NNN"
disable-model-invocation: true
---

# Validación de specs

Actúa como **orquestador** de la validación de una spec. Tú no ejecutas las comprobaciones técnicas: las hace el subagente `spec-verifier` en modo `validacion`. Tú le pasas la entrada, recoges las comprobaciones manuales del usuario, escribes `validation.md` y propones el siguiente paso.

## Reglas innegociables

1. **La spec es la referencia**. Se valida contra los RF, RN, CB y RNF vigentes de `spec.md` y sus CA. Los elementos tachados se ignoran.
2. **Independencia**: solo hacen falta `spec.md` y el código. `design.md`, `tasks.md` y `progress.md` se usan si existen, pero no son necesarios, y lo que digan no sustituye a la evidencia.
3. **No se modifica nada** salvo `validation.md`: ni código, ni tests, ni la spec, ni los demás documentos.
4. **Ningún CA se da por bueno sin evidencia**. Lo que no se puede comprobar automáticamente lo confirma el usuario.
5. **Idioma**: la estructura de `validation.md` va en español, como en la plantilla. El contenido va en el idioma del usuario.

---

## Procedimiento

### Paso 0: Localizar la spec
- Toma el ID de `$ARGUMENTS`. Si no hay ninguno, lista las carpetas `specs/REQ-*` y pregunta cuál validar.
- Lee `specs/REQ-NNN-*/spec.md`. Si no existe, detente y sugiere `/spec-generator`.
- Si el **Estado** es `Borrador` o hay **Preguntas abiertas**, avisa de que la validación se hará contra una spec no cerrada y anótalo en `validation.md`.
- Anota qué documentos opcionales existen (`design.md`, `tasks.md`, `progress.md`) y, si son de otra versión de la spec, avísalo.
- Si existe `progress.md` y no está `Completado`, avisa de que la implementación puede estar a medias y pregunta con AskUserQuestion si continuar. Las tareas `Hecha · pendiente de comprobación manual` no cuentan como implementación a medias: se comprueban en el Paso 2.
- Si ya existe `validation.md`, se sobrescribe.

### Paso 1: Verificar
Lanza `spec-verifier` en modo `validacion` con la ruta de la spec y las de los documentos opcionales que existan.

### Paso 2: Comprobaciones manuales
Para cada CA marcado como ✋ (manual) o 🔍 (revisión de código sin test):
- pregúntale al usuario con AskUserQuestion si se cumple, describiendo qué tiene que comprobar. Agrupa hasta 4 CA por llamada.
- Opciones: **Se cumple**, **No se cumple**, **No lo he podido comprobar**.
- Incluye también las tareas que `progress.md` marque como pendientes de comprobación manual.

### Paso 3: Generar `validation.md`
Rellena `${CLAUDE_SKILL_DIR}/assets/validation-template.md` y escríbelo en `specs/REQ-NNN-slug/validation.md`:
- **Resultado**, aplicando la primera regla que se cumpla:
  1. `No validado`: algún CA falla (❌ o confirmado por el usuario como no cumplido), alguna tarea manual se ha confirmado como no cumplida, algún CA tiene un test que no lo refleja fielmente (⚠️), se ha invadido *Fuera de Alcance* o hay algún fallo de tipo `spec`;
  2. `Validado con reservas`: algún CA solo tiene evidencia 🔍 sin confirmar, el usuario no lo pudo comprobar, o algún RF/RN/CB/RNF medible vigente no tiene CA (hueco de trazabilidad; no se anota como fallo `spec`);
  3. `Validado`: en cualquier otro caso. Todos los CA vigentes tienen evidencia ✅ (test o confirmación del usuario).
- **Fallos**: uno por fila con el CA (si aplica), la tarea (si hay `tasks.md`), el tipo y el motivo. Todo `No validado` tiene al menos una fila. Una tarea manual no cumplida sin CA se anota con tipo `implementacion`. Acción por tipo:
  - `implementacion`, `test` o `alcance` → corregir el código o el test (a mano o con Claude) y volver a lanzar `/spec-validator REQ-NNN`;
  - `spec` → propón el texto de la pregunta abierta para `/spec-generator REQ-NNN`; después tocará `/spec-designer` y `/spec-implementer`.

### Paso 4: Cierre
Informa al usuario de:
- la ruta de `validation.md` y el resultado;
- el número de CA validados sobre el total, y cuántos por test o por comprobación manual;
- los fallos y qué hacer con cada uno.

Si el resultado es `Validado`, ofrece hacer commit de `validation.md`; no lo hagas sin confirmación.
