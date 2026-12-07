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

Abre este repo con tu herramienta de IA, o referencia su `AGENTS.md` desde la
configuración de instrucciones de la app:

```
Lee y aplica /ruta/a/IA/AGENTS.md.
```

Si la app soporta imports:

```
@/ruta/a/IA/AGENTS.md
```

## Crear una skill

```bash
cp templates/SKILL.md skills/mi-skill/SKILL.md
```

Edita el frontmatter (`name`, `description`), escribe los pasos y añade la
skill al índice de `AGENTS.md`.
