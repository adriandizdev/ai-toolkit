# tasks.md: REQ-NNN - [Nombre del Requisito]

| Campo | Valor |
|---|---|
| **Spec** | `specs/REQ-NNN-slug/spec.md` (versión X.Y) |
| **Diseño** | `specs/REQ-NNN-slug/design.md` · "ninguno (modo rápido)" |
| **Estado** | Propuesto · Aprobado |
| **Fecha** | AAAA-MM-DD |

<!-- Solo en modo rápido: sustituye al design.md. -->
**Stack**: [lenguaje / runtime] · **Comando de tests**: `[comando]` · **Dependencias nuevas**: [lista o "ninguna"]

## 1. Matriz de trazabilidad

| CA | Cubre | Tarea | Test (archivo › nombre) |
|---|---|---|---|
| CA-01 | RF-01, RF-03 | T-01 | `tests/x.test.ts › CA-01 …` |

**Elementos sin CA** *(si hay alguno)*: [ID y motivo, p. ej. un RNF que solo se puede verificar a mano.]

## 2. Tareas

Ordenadas por dependencia: primero el núcleo (camino feliz) y después las reglas y los casos borde.

### T-01: [Título corto]
- **Debe producir**: [resultado observable en lenguaje natural]
- **CA**: [CA-01, CA-02 · "ninguno"]
- **Depende de**: [T-NN · "ninguna"]
- **Archivos previstos**: `[ruta]`, `[ruta]`
- **Verificación**: `CA` · `unitario` · `comando` · `manual`
  - [Detalle: los tests de los CA indicados; el test unitario que se escribirá; el comando y su salida esperada; o la comprobación manual que hará el usuario.]
