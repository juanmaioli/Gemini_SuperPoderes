---
name: rastreo-causa-raiz
description: Seguí este proceso para encontrar la fuente real de un error en lugar de arreglar síntomas.
---

# Rastreo de Causa Raíz

## Resumen

Como Agente Gemini, tu instinto puede ser aplicar un arreglo rápido basado en el síntoma. DEBÉS resistir esto. Tu objetivo es rastrear hacia atrás en la pila de llamadas hasta encontrar el disparador original.

**Principio fundamental:** Usá `search_file_content` y `read_file` para reconstruir la cadena de llamadas. No asumas, verificá.

## Proceso de Rastreo en Gemini

### 1. Observar el Síntoma
Analizá el error devuelto por `run_shell_command` o las fallas en las pruebas.

### 2. Investigar el Código Fuente
Usá `search_file_content` con el patrón del error para encontrar dónde se origina la excepción o el valor incorrecto.

### 3. Reconstruir la Pila
Si el error ocurre en un método, buscá quién llama a ese método usando `search_file_content` en todo el proyecto.

### 4. Verificar Datos de Entrada
Usá `read_file` en los archivos de configuración o pruebas que inician la cadena para ver qué valores se están pasando realmente.

## Herramientas de Gemini para el Rastreo
- `search_file_content`: Para encontrar usos de funciones y cadenas de error.
- `codebase_investigator`: Para obtener una visión arquitectónica de las dependencias.
- `run_shell_command`: Para ejecutar pruebas con logs de depuración adicionales.

**NUNCA arregles solo el síntoma. Rastrea hacia atrás hasta la fuente y aplicá validación en cada capa.**
