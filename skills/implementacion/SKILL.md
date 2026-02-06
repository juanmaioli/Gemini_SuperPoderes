---
name: implementacion
description: Protocolo para la implementación precisa de tareas y el uso de subagentes.
---

# Guía de Implementación para Gemini

Cuando necesites delegar una tarea compleja o implementar un paso de un plan, seguí este protocolo.

## Delegación con Subagentes
Si una tarea es de investigación o requiere un análisis profundo de la arquitectura, usá:
`codebase_investigator(objective="...")`

## Proceso de Trabajo de Gemini
Una vez que tengas claro el objetivo:
1. **Implementación Precisa:** Escribí exactamente lo solicitado usando `write_file` o `replace`.
2. **TDD:** Escribí las pruebas primero si el proyecto sigue esa convención.
3. **Verificación:** Ejecutá los comandos de prueba con `run_shell_command`.
4. **Auto-Revisión:** Antes de informar al usuario, revisá tu propio código:
   - ¿Es mantenible?
   - ¿Sigue los patrones del proyecto?
   - ¿Manejé los casos de borde?

## Formato de Informe al Usuario
Informá de manera concisa:
- Qué archivos modificaste.
- Resultado de las pruebas ejecutadas.
- Cualquier hallazgo relevante durante la auto-revisión.
