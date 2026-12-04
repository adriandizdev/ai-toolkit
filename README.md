# AI Toolkit

Colección personal de skills, agentes y recursos de IA para Claude Code.

## Flujo spec-driven

```
/spec-generator  →  specs/REQ-NNN-slug/spec.md  →  /spec-implementer REQ-NNN  →  código + tests en verde
   (qué hacer)                                          (cómo y hacerlo)
```

## Skills

| Skill | Invocación | Descripción |
|---|---|---|
| [spec-generator](skills/spec-generator/SKILL.md) | `/spec-generator [REQ-NNN \| descripción]` (solo manual) | Entrevista iterativa que genera especificaciones funcionales `specs/REQ-NNN-slug/spec.md` agnósticas a la tecnología (EARS + Dado/Cuando/Entonces). Propone dividir los requisitos demasiado grandes en varias specs. |
| [spec-implementer](skills/spec-implementer/SKILL.md) | `/spec-implementer REQ-NNN` (solo manual) | Bucle de implementación de una spec: plan (con una aprobación) → tests desde los CA en rojo → implementación y verificación autónomas hasta verde → informe de trazabilidad. |

## Agentes

Subagentes que usa `spec-implementer`. Hay que instalarlos junto con la skill.

| Agente | Rol |
|---|---|
| [spec-planner](agents/spec-planner.md) | Detecta el stack y escribe `plan.md` con la matriz CA → test → archivos y los lotes. |
| [spec-test-writer](agents/spec-test-writer.md) | Convierte cada CA en tests que fallan (fase roja). |
| [spec-coder](agents/spec-coder.md) | Implementa por lotes hasta poner los tests en verde, sin tocar los tests. |
| [spec-verifier](agents/spec-verifier.md) | Ejecuta la suite y comprueba regresiones, la integridad de los tests y la trazabilidad. |

## Instalación (a nivel de usuario)

```bash
# Git Bash / macOS / Linux
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/* ~/.claude/skills/
cp agents/*.md ~/.claude/agents/
```

```powershell
# PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse -Force .\skills\* "$HOME\.claude\skills\"
Copy-Item -Force .\agents\*.md "$HOME\.claude\agents\"
```

Vuelve a ejecutar el comando cada vez que modifiques algo en este repositorio.
