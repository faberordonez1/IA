# Compatibilidad por herramienta

Este repo usa dos estándares abiertos:

- **`AGENTS.md`** para instrucciones persistentes.
- **Agent Skills** (`skills/<id>/SKILL.md`) para procedimientos bajo demanda.

Abre la carpeta `IA` (o un proyecto que lo incluya) y la mayoría de
herramientas lo detectan sin configuración extra.

| Herramienta | Instrucciones | Skills |
| --- | --- | --- |
| OpenCode | `AGENTS.md` en la raíz | `.opencode/skills/`, `.agents/skills/` o `skills` vía config |
| Codex | `AGENTS.md` en la raíz | `.agents/skills/` |
| Claude Code | `AGENTS.md` (desde v2.1.277, sin `CLAUDE.md`) | `.claude/skills/` |
| Windsurf / Devin Desktop | `AGENTS.md` en la raíz | `.agents/skills/` o `.windsurf/skills/` |
| Cline | `AGENTS.md` en la raíz | `.cline/skills/` o `.agents/skills/` |
| Cursor | `AGENTS.md` (soporte reciente) o `.cursor/rules/` | Sin ruta global verificada |
| Copilot | `.github/copilot-instructions.md` o `AGENTS.md` | — |

## Detalle

- **OpenCode** descubre skills en `.opencode/skills` y `.agents/skills` del
  proyecto. Para enlazar `skills/` sin mover archivos, se puede añadir al
  `opencode.jsonc`:
  ```jsonc
  { "skills": ["./skills"] }
  ```
- **Codex** lee skills de `.agents/skills` y de `~/.agents/skills` (global).
  La suma de `AGENTS.md` está limitada a 32 KiB.
- **Claude Code** lee `AGENTS.md` directamente desde v2.1.277 si no hay
  `CLAUDE.md`. Sus skills viven en `.claude/skills/` o `~/.claude/skills/`.
- **Windsurf / Devin** lee `AGENTS.md` como regla always-on. Su regla global
  tiene límite de ~6000 caracteres, por eso `AGENTS.md` es conciso.
- **Cline** lee `AGENTS.md` en la raíz y skills en `.cline/skills/`,
  `.clinerules/skills/` o `.agents/skills/`.
- **Cursor** y **Copilot** varían por versión; si no detectan `AGENTS.md`,
  usa sus archivos de reglas por proyecto.

## Pendiente

- Evaluar una instalación global opcional (symlinks o referencias en la
  configuración de cada herramienta) para usar las skills en cualquier
  proyecto, no solo dentro de `IA/`.
