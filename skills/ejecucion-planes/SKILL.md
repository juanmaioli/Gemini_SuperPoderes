---
name: ejecucion-planes
description: Ejecutá planes de forma sistemática con verificaciones en cada paso.
---

# Ejecución de Planes

Como Agente Gemini, seguí este protocolo de ejecución:

1. Activá la habilidad de ejecución si está disponible: `activate_skill(name="superpowers:executing-plans")`.
2. Usá `replace` o `write_file` para actualizar tu progreso en el archivo del plan.
3. No saltes pasos; verificá cada tarea antes de pasar a la siguiente usando `run_shell_command` para los tests.
4. Informá al usuario tras completar cada lote lógico de tareas.
