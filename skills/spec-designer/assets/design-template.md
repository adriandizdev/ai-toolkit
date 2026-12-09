# design.md: REQ-NNN - [Nombre del Requisito]

| Campo | Valor |
|---|---|
| **Spec** | `specs/REQ-NNN-slug/spec.md` (versión X.Y) |
| **Estado** | Propuesto · Aprobado |
| **Fecha** | AAAA-MM-DD |

## 1. Stack detectado

- **Lenguaje / runtime**: [p. ej. Node 22, Python 3.12]
- **Framework de tests**: [existente, propuesto o "ninguno" si el usuario no quiere tests automáticos]
- **Comando de tests**: `[comando para ejecutar la suite completa]`
- **Comando de tests por CA** *(opcional)*: `[comando para filtrar por nombre, p. ej. -t "CA-03"]`
- **Dependencias nuevas**: [lista o "ninguna"]

## 2. Encaje en el código existente

[2–5 líneas: dónde vive la funcionalidad, qué módulos se reutilizan y qué convenciones del proyecto se siguen.]

## 3. Decisiones de diseño

- **D-01**: [decisión] — **Motivo**: [por qué esta y no otra]. **Afecta a**: [RF/RN/CB/RNF]

## 4. Interfaz pública

[Cómo se usa la funcionalidad desde fuera: funciones, módulos, pantallas, comandos o endpoints. Es lo que usarán los tests de los CA.]

## 5. Supuestos y riesgos

- **Supuestos aplicados**: [SUP de la spec y PA aceptadas como supuestos]
- **Riesgos de testabilidad**: [p. ej. dependencia del reloj del sistema → se inyectará una fecha controlable en los tests]
- **Otros riesgos**: [p. ej. migración de datos existentes]
