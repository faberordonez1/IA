---
name: terminal-shortcuts
description: Define y gestiona atajos de terminal (aliases) en Git Bash, con el formato y el atajo `f` que lista cada atajo con su descripción. Úsala cuando el usuario pida un alias, atajo, abreviatura de comandos o configurar Git Bash/.bashrc.
---

# Atajos de terminal para Git Bash

## Cuándo usar

- Crear, editar o listar aliases en Git Bash.
- Definir cómo deben escribirse los atajos.
- El usuario quiere escribir `f` y ver todos sus atajos.

## ¿Dónde se guardan?

En `~/.bashrc`, el archivo de configuración principal de Bash. En Git Bash
(Windows), `~` es `C:\Users\<usuario>`.

## Definición obligatoria

Los atajos se escriben en `~/.bashrc` con este formato exacto:

```bash
alias nombre='comando'  # descripción breve
```

Reglas:

- Un alias por línea.
- La descripción va después de `#`, en la misma línea.
- Nombre único; no redefinir comandos del sistema.
- Comillas simples para comandos fijos.

### Bloque de atajos

El siguiente bloque debe estar al final de `~/.bashrc`:

```bash
# >>> shortcuts >>>
f() { awk -F'#' '/^alias / && $2 ~ /[^ ]/ { n=$1; sub(/^alias /,"",n); sub(/=.*/,"",n); d=$2; sub(/^ +/,"",d); printf "  %-20s %s\n", n, d }' "$HOME/.bashrc"; }

alias nombre='comando'  # descripción breve
# <<< shortcuts <<<
```

La función `f` muestra cada atajo y su descripción, sin imprimir el comando.

## Añadir un atajo

1. Añade una línea dentro del bloque `# >>> shortcuts >>>` de `~/.bashrc`.
2. Usa el formato `alias nombre='comando'  # descripción`.
3. Recarga con `source ~/.bashrc`.
4. Verifica con `f`.

Ejemplo:

```bash
alias ia='cd ~/Escritorio/DEV/IA'  # Abre el repo IA
```

Si el usuario no da descripción, propón una y confírmala antes de escribir.

## Verificación

- `bash -n ~/.bashrc` termina sin errores.
- `f` lista el atajo nuevo con su descripción.
- `type <atajo>` confirma que existe.
- Abre una terminal nueva y repite `f` para confirmar que persiste.
