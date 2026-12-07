---
name: terminal-shortcuts
description: Crea y gestiona atajos de terminal (aliases) en Git Bash y deja el atajo `f` para listarlos con su descripción. Úsala cuando el usuario pida un alias, atajo, abreviatura de comandos o configurar Git Bash/.bashrc.
---

# Atajos de terminal para Git Bash

## Cuándo usar

- Crear, editar o listar aliases en Git Bash.
- El usuario quiere escribir `f` y ver todos sus atajos.
- Configurar por primera vez los atajos en una máquina.

## ¿Dónde se guardan los atajos?

Todo va directamente en `~/.bashrc`, el archivo de configuración principal de
Bash. No hay archivo adicional: al abrir una terminal, Bash carga ese archivo
y los atajos quedan disponibles.

## Archivos

- `~/.bashrc` — configuración principal; aquí viven los atajos.
- `~/.bash_profile` — asegura que `.bashrc` se cargue en Git Bash.
- En Git Bash (Windows), `~` es `C:\Users\<usuario>`.

## Instalación inicial

1. **Obligatorio**: añade el contenido de `assets/bashrc.template` al final de
   `~/.bashrc`. No improvises otro formato: el template define el bloque `f`
   y la convención de descripciones. El atajo `f` es uno más y se puede
   editar como cualquier otro.
2. Si Git Bash no carga `.bashrc`, añade a `~/.bash_profile`:

   ```bash
   [ -f "$HOME/.bashrc" ] && . "$HOME/.bashrc"
   ```

3. Recarga la configuración: `source ~/.bashrc`
4. Verifica: `f` y `type <atajo>`

No dupliques líneas: busca el bloque `# >>> shortcuts >>>` en `~/.bashrc`
antes de añadir.

## Añadir un atajo

**La descripción es obligatoria** y va como comentario al final de la línea:

```bash
alias ia='cd ~/Escritorio/DEV/IA'  # Abre el repo IA
```

Reglas:

- Un alias por línea, al final de `~/.bashrc`; no sobrescribas los existentes.
- Nombre único; no redefinas comandos del sistema.
- Comillas simples para comandos fijos.
- Descripción breve (máximo ~60 caracteres) después de `#`.
- Recarga con `source ~/.bashrc`.
- Si el usuario no da descripción, propón una y confírmala antes de escribir.

Para comandos con argumentos, define una función y añádela al archivo; `f`
solo lista líneas que empiezan por `alias`.

## Verificación

- `bash -n ~/.bashrc` termina sin errores.
- `f` lista el atajo nuevo con su descripción.
- `type <atajo>` confirma que existe.
- Abre una terminal nueva y repite `f` para confirmar que persiste.
