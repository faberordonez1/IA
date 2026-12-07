# IA

Toolkit de instrucciones y skills reutilizables para agentes de IA.
Un único `AGENTS.md` como punto de entrada y skills en `skills/<id>/SKILL.md`
que el agente carga bajo demanda.

## Estructura

```
IA/
├── AGENTS.md            # punto de entrada
├── skills/              # una carpeta por skill
│   └── example-skill/
│       └── SKILL.md
├── templates/
│   └── SKILL.md         # plantilla para crear skills
└── docs/
    └── compatibility.md # notas de compatibilidad
```

## Uso

Abre este repo con tu herramienta de IA o referencia su `AGENTS.md` desde la
configuración de instrucciones de la app.

Ejemplo genérico (apps que solo aceptan texto):

```
Lee /ruta/a/IA/AGENTS.md y sigue sus instrucciones. Cuando la tarea coincida
con una skill del índice, abre y aplica su `skills/<id>/SKILL.md`.
```

### OpenCode

En `opencode.jsonc`, global (`~/.config/opencode/opencode.jsonc`) o del proyecto:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["/ruta/a/IA/AGENTS.md"],
  "skills": ["/ruta/a/IA/skills"]
}
```

### Claude Code

En `CLAUDE.md`, global (`~/.claude/CLAUDE.md`) o del proyecto:

```md
@/ruta/a/IA/AGENTS.md
```

Si tu versión no soporta imports, usa el ejemplo genérico de arriba.

## Crear una skill

```bash
cp templates/SKILL.md skills/mi-skill/SKILL.md
```

Edita el frontmatter (`name`, `description`), escribe los pasos y añade la
skill al índice de `AGENTS.md`.
