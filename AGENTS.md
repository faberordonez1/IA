# IA — Toolkit de agentes

Repositorio de instrucciones y skills reutilizables para agentes de IA
(OpenCode, Codex, Claude Code, Windsurf/Devin, Cline, Cursor, Copilot).

## Cómo funciona

- Este archivo (`AGENTS.md`) es la fuente de verdad y se lee como instrucciones
  del proyecto en la mayoría de herramientas.
- Las skills viven en `skills/<id>/SKILL.md` y se cargan bajo demanda cuando la
  tarea coincide con su `description`.
- Claude Code (≥ 2.1.277) lee este archivo directamente si no existe `CLAUDE.md`.

## Índice de skills

| ID | Cuándo usar |
| --- | --- |
| `example-skill` | Referencia de formato; genera un README para un proyecto |
| `terminal-shortcuts` | Crea atajos de terminal en Git Bash y los lista con `f` |

Mantén esta tabla actualizada cada vez que añadas una skill.

## Crear una skill

1. Copia `templates/SKILL.md` a `skills/<id>/SKILL.md`.
2. Usa un ID único en kebab-case (`code-review`, `git-helper`).
   El nombre del directorio debe coincidir con el campo `name`.
3. Completa el frontmatter:
   - `name`: nombre legible de la skill.
   - `description`: qué hace y cuándo usarla, con palabras clave de activación.
4. Deja los recursos al lado del `SKILL.md` (`scripts/`, `references/`, `assets/`).
   Las rutas dentro de la skill son relativas a su directorio.
5. Añade la skill al índice de arriba.

## Convenciones

- Una skill = un trabajo concreto. Si crece demasiado, divídela.
- Escribe pasos imperativos con entradas y salidas explícitas.
- No incluyas secretos, tokens ni rutas absolutas de tu máquina.
- Mantén este archivo conciso (menos de 6000 caracteres) porque algunas
  herramientas lo cargan siempre y tienen límite de tamaño.
- El detalle extenso va en `docs/` o dentro de cada skill, no aquí.

## Verificación antes de commitear

- Todo `SKILL.md` tiene `name` y `description`.
- El ID del directorio coincide con `name` y está en el índice.
- No hay secretos ni archivos generados.
