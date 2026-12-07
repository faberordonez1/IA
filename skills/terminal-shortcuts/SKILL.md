---
name: terminal-shortcuts
description: Crea y gestiona atajos de terminal (aliases) en Git Bash y deja el atajo `f` para listarlos con su descripción. Úsala cuando el usuario pida un alias, atajo, abreviatura de comandos o configurar Git Bash/.bashrc.
---

# Atajos de terminal para Git Bash

## Cuándo usar

- Crear, editar o listar aliases en Git Bash.
- El usuario quiere escribir `f` y ver todos sus atajos.
- Configurar por primera vez los atajos en una máquina.

## ¿Qué es `~/.bash_shortcuts`?

Es un archivo de texto propio (no viene con Git Bash) donde se guardan los
atajos como un script Bash normal: aliases. `~/.bashrc` lo carga
al abrir la terminal.

El nombre es solo una convención:

- El prefijo `_` lo agrupa con archivos de configuración.
- `shortcuts` significa "atajos".
- Podría llamarse `~/.bash_aliases`; usamos `~/.bash_shortcuts` para no
  mezclarlo con otros archivos.

## Archivos

- `~/.bash_shortcuts` — atajos gestionados (fuente de verdad).
- `~/.bashrc` — carga el archivo anterior.
- `~/.bash_profile` — asegura que `.bashrc` se cargue en Git Bash.
- En Git Bash (Windows), `~` es `C:\Users\<usuario>`.

## Instalación inicial

1. Si no existe `~/.bash_shortcuts`, créalo copiando
   `assets/bash_shortcuts.template`. El template incluye el atajo `f` que
   lista los atajos; es un atajo normal y se puede editar como cualquier otro.
2. Añade a `~/.bashrc`, si no está ya:

   ```bash
   # >>> shortcuts >>>
   [ -f "$HOME/.bash_shortcuts" ] && . "$HOME/.bash_shortcuts"
   # <<< shortcuts <<<
   ```

3. Si Git Bash no carga `.bashrc`, añade a `~/.bash_profile`:

   ```bash
   [ -f "$HOME/.bashrc" ] && . "$HOME/.bashrc"
   ```

4. Recarga la configuración: `source ~/.bashrc`
5. Verifica: `f` y `type <atajo>`

No dupliques bloques: busca el marcador `# >>> shortcuts >>>` antes de añadir.

## Añadir un atajo

**La descripción es obligatoria** y va como comentario al final de la línea:

```bash
alias ia='cd ~/Escritorio/DEV/IA'  # Abre el repo IA
```

Reglas:

- Un alias por línea, al final de `~/.bash_shortcuts`; no sobrescribas los
  existentes.
- Nombre único; no redefinas comandos del sistema.
- Comillas simples para comandos fijos.
- Descripción breve (máximo ~60 caracteres) después de `#`.
- Recarga con `source ~/.bashrc`.
- Si el usuario no da descripción, propón una y confírmala antes de escribir.

Para comandos con argumentos, define una función y añádela al archivo; `f`
solo lista líneas que empiezan por `alias`.

## Verificación

- `bash -n ~/.bash_shortcuts` termina sin errores.
- `f` lista el atajo nuevo con su descripción.
- `type <atajo>` confirma que existe.
- Abre una terminal nueva y repite `f` para confirmar que persiste.
