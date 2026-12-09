# validation.md: REQ-NNN - [Nombre del Requisito]

| Campo | Valor |
|---|---|
| **Spec** | `specs/REQ-NNN-slug/spec.md` (versión X.Y · Estado de la spec) |
| **Resultado** | Validado · Validado con reservas · No validado |
| **Fecha** | AAAA-MM-DD |
| **Documentos usados** | [design.md, tasks.md, progress.md · "solo la spec"] |
| **Comando de tests** | `[comando]` · "no hay suite" |
| **Commit validado** | `[hash]` · "sin git" |

## 1. Criterios de aceptación

| CA | Evidencia | Estado | Detalle |
|---|---|---|---|
| CA-01 | test `tests/x.test.ts › CA-01 …` | ✅ | |
| CA-02 | manual (usuario) | ✅ | [qué se comprobó] |

**Resumen**: [n] / [total] CA validados · [n] por test · [n] por comprobación manual.

## 2. Trazabilidad

| Elemento | CA | Evidencia | Estado |
|---|---|---|---|
| RF-01 | CA-01 | test | ✅ |

**Cobertura**: [%] de los elementos vigentes con evidencia ✅.
**Huecos** *(si hay alguno)*: [elementos sin CA o con CA sin evidencia]

## 3. Otras comprobaciones

- **Fuera de alcance**: [respetado · invadido: qué]
- **RNF no verificables automáticamente**: [lista y cómo se comprobaron]

## 4. Fallos

*(Solo si el resultado no es `Validado`.)*

| CA | Tarea | Tipo | Motivo |
|---|---|---|---|
| CA-03 · "—" | T-03 · "—" | implementacion · test · alcance · spec | [en una línea] |

- **Tipos `implementacion`, `test` y `alcance`** → corregir el código o el test y volver a lanzar `/spec-validator REQ-NNN`.
- **Tipo `spec`**: [pregunta abierta propuesta] → `/spec-generator REQ-NNN`, después `/spec-designer REQ-NNN` y `/spec-implementer REQ-NNN`.
