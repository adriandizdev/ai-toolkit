# AI Toolkit

Colección personal de skills, agentes y recursos de IA para Claude Code.

## Flujo spec-driven

Tres fases. Cada una deja sus documentos en `specs/REQ-NNN-slug/`.

```
1 · DEFINIR                              2 · IMPLEMENTAR              3 · VALIDAR
/spec-generator    →  /spec-designer  →  /spec-implementer       →  /spec-validator
spec.md               design.md          código + tests              validation.md
(qué, sin tecnología)  tasks.md          por tarea, progress.md      (spec → CA → evidencia)
                      (cómo y en qué tareas)
```

- **Definir**: la spec describe el *qué* sin tecnología. Después, el diseño preliminar y la división en tareas se aprueban antes de escribir código, y al aprobarlos se confirman en un commit local. Para cambios pequeños hay un modo rápido (sin `design.md`, con una sola tarea).
- **Implementar**: tarea a tarea en la rama actual. En cada tarea un subagente escribe el código y sus tests, otro verifica que los tests reflejan los criterios de aceptación y pasan sin regresiones, y se hace un commit local por tarea. Las tareas sin test se verifican con un comando o una comprobación manual. Nunca hace push.
- **Validar**: independiente de la fase 2 (sirve también para código escrito a mano). Si algo falla, indica si hay que corregir el código o los tests y volver a validar, o redefinir la spec.

## Skills

| Fase | Skill | Invocación | Descripción |
|---|---|---|---|
| 1 | [spec-generator](skills/spec-generator/SKILL.md) | `/spec-generator [REQ-NNN \| descripción]` (solo manual) | Entrevista iterativa que genera especificaciones funcionales `specs/REQ-NNN-slug/spec.md` agnósticas a la tecnología (EARS + Dado/Cuando/Entonces). Propone dividir los requisitos demasiado grandes en varias specs. |
| 1 | [spec-designer](skills/spec-designer/SKILL.md) | `/spec-designer REQ-NNN` (solo manual) | Lee el código y genera el diseño preliminar (`design.md`) y las tareas con su verificación (`tasks.md`), con una aprobación del usuario. |
| 2 | [spec-implementer](skills/spec-implementer/SKILL.md) | `/spec-implementer REQ-NNN` (solo manual) | Bucle autónomo tarea a tarea: el coder implementa y escribe los tests, el verificador lo comprueba, y se itera hasta que pasa. Registra el avance en `progress.md`. |
| 3 | [spec-validator](skills/spec-validator/SKILL.md) | `/spec-validator REQ-NNN` (solo manual) | Comprueba que el código cumple la spec (tests, revisión del código y comprobaciones manuales) y genera `validation.md` con la trazabilidad y los fallos, cada uno con su acción. |

## Agentes

Subagentes que usan las skills. Hay que instalarlos junto con ellas.

| Agente | Lo usa | Rol |
|---|---|---|
| [spec-planner](agents/spec-planner.md) | spec-designer | Detecta el stack y escribe `design.md` y `tasks.md` con la matriz CA → tarea → test. |
| [spec-coder](agents/spec-coder.md) | spec-implementer | Implementa una tarea y escribe sus tests (de sus CA y unitarios) hasta que pasa su verificación. |
| [spec-verifier](agents/spec-verifier.md) | spec-implementer, spec-validator | Por tarea: comprueba que los tests reflejan sus CA y pasan, sin regresiones ni trampas. En validación: evidencia y trazabilidad de toda la spec. |

## Instalación (a nivel de usuario)

```bash
# Git Bash / macOS / Linux
mkdir -p ~/.claude/skills ~/.claude/agents
for d in skills/*/; do n=$(basename "$d"); rm -rf ~/.claude/skills/"$n"; cp -r "$d" ~/.claude/skills/"$n"; done
cp agents/*.md ~/.claude/agents/
```

```powershell
# PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Get-ChildItem -Directory .\skills | ForEach-Object {
  Remove-Item -Recurse -Force "$HOME\.claude\skills\$($_.Name)" -ErrorAction SilentlyContinue
  Copy-Item -Recurse $_.FullName "$HOME\.claude\skills\$($_.Name)"
}
Copy-Item -Force .\agents\*.md "$HOME\.claude\agents\"
```

Vuelve a ejecutar el comando cada vez que modifiques algo en este repositorio. Cada skill del repositorio se borra y se copia de nuevo, así que no quedan archivos que se hayan eliminado aquí; tus otras skills y agentes no se tocan. Los agentes son archivos sueltos: si se elimina uno del repositorio, bórralo también de `~/.claude/agents/`.
