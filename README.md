# IA

Toolkit de instrucciones y skills reutilizables para agentes de IA.

La idea es simple: **un solo lugar** donde viven las reglas y las habilidades,
y que cualquier herramienta (OpenCode, Codex, Claude Code, Windsurf/Devin,
Cline, Cursor, Copilot) pueda leerlas al abrir este repositorio.

## Estructura

```
IA/
├── AGENTS.md            # fuente de verdad (instrucciones del proyecto)
├── CLAUDE.md            # importa AGENTS.md para Claude Code
├── skills/              # skills, una carpeta por skill
│   └── example-skill/
│       └── SKILL.md
├── templates/
│   └── SKILL.md         # plantilla para crear skills
└── docs/
    └── compatibility.md # cómo lo lee cada herramienta
```

## Uso rápido

1. Clona el repo:
   ```bash
   git clone https://github.com/faberordonez1/IA
   ```
2. Abre la carpeta `IA` con tu herramienta de IA.
3. La herramienta lee `AGENTS.md` (o `CLAUDE.md`) y descubre las skills de
   `skills/`.

## Crear una skill

```bash
cp templates/SKILL.md skills/mi-skill/SKILL.md
```

Edita el frontmatter (`name`, `description`), escribe los pasos y añade la
skill al índice de `AGENTS.md`.

## Estado

- [x] Estructura base
- [x] Skill de ejemplo y plantilla
- [ ] Skills reales (`code-review`, `git-helper`, `scaffold-project`)
- [ ] Instalación global opcional (symlinks o referencias en config)

Ver `docs/compatibility.md` para el detalle por herramienta.
