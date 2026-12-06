---
name: example-skill
description: Genera un README claro para un proyecto a partir de su estructura y archivos de configuración. Úsala cuando falte documentación de entrada o el README esté desactualizado.
---

# Generar README de proyecto

## Cuándo usar

- El proyecto no tiene `README.md`.
- El README existente no explica instalación, uso o estructura.

## Entradas

- Ruta raíz del proyecto.
- Archivos de configuración (`package.json`, `pyproject.toml`, `go.mod`, etc.).

## Pasos

1. Lista la estructura relevante (ignora `node_modules`, `dist`, `.git`).
2. Lee los archivos de configuración para detectar lenguaje, dependencias y
   comandos de build/test.
3. Redacta el README con estas secciones:
   - Nombre y propósito.
   - Requisitos previos.
   - Instalación.
   - Uso y ejemplos.
   - Estructura del proyecto.
   - Cómo ejecutar tests.
4. Verifica que los comandos escritos existan en la configuración.
5. Muestra el resultado antes de escribir el archivo.

## Verificación

- Los comandos del README son ejecutables tal cual.
- No se inventan dependencias ni badges.
