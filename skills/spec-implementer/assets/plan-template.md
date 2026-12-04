# plan.md: REQ-NNN - [Nombre del Requisito]

| Campo | Valor |
|---|---|
| **Spec** | `specs/REQ-NNN-slug/spec.md` (versión X.Y) |
| **Estado** | Propuesto · Aprobado |
| **Fecha** | AAAA-MM-DD |

## 1. Stack detectado

- **Lenguaje / runtime**: [p. ej. Node 22, Python 3.12]
- **Framework de tests**: [existente o propuesto]
- **Comando de tests**: `[comando para ejecutar la suite completa]`
- **Comando de tests por CA** *(opcional)*: `[comando para filtrar por nombre, p. ej. -t "CA-03"]`
- **Dependencias nuevas**: [lista o "ninguna"]

## 2. Encaje en el código existente

[2–5 líneas: dónde vive la funcionalidad, qué módulos se reutilizan y qué convenciones del proyecto se siguen.]

## 3. Matriz de trazabilidad

| CA | Cubre | Test (archivo › nombre) | Archivos de implementación | Lote |
|---|---|---|---|---|
| CA-01 | RF-01, RF-03 | `tests/x.test.ts › CA-01 …` | `src/…` | L1 |

**Elementos sin CA** *(si hay alguno)*: [ID y motivo, p. ej. un RNF que solo se puede verificar a mano.]

## 4. Lotes

Ordenados por dependencia: primero el núcleo y después los casos borde.

- **L1** — CA-01, CA-02: [qué se construye]
- **L2** — CA-03: [qué se construye]

## 5. Supuestos y riesgos

- **Supuestos aplicados**: [SUP de la spec y PA aceptadas como supuestos]
- **Riesgos**: [p. ej. dependencia del reloj del sistema → se inyectará una fecha controlable en los tests]
