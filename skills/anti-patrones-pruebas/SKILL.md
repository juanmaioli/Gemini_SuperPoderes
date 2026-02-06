---
name: anti-patrones-pruebas
description: Evitá los anti-patrones de prueba para asegurar un sistema robusto y confiable.
---

# Leyes de Hierro de Pruebas para Gemini

Como Agente Gemini, debés evitar los anti-patrones de prueba para asegurar que el sistema sea robusto.

## Las Tres Leyes
1. **NUNCA pruebes el comportamiento de un mock:** Los mocks son para aislar, no para validar. Probá el comportamiento real del componente.
2. **NUNCA añadas métodos "solo para pruebas" en producción:** Si necesitás limpiar el estado, usá utilidades de prueba externas.
3. **NUNCA uses mocks sin entender las dependencias:** Antes de simular, usá `search_file_content` para entender cómo interactúan los componentes.

## Señales de Alerta para Gemini
- ¿La configuración del mock es más larga que la lógica de la prueba?
- ¿La prueba falla si quitás el mock pero el código real parece estar bien?
- ¿Estás simulando algo "solo por las dudas"?

**Si detectás estas señales, detenete y reconsiderá si una prueba de integración con componentes reales sería más simple y efectiva.**
