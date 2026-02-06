# Mejoras en las Habilidades a partir del Feedback de los Usuarios

**Fecha:** 28-11-2025
**Estado:** Borrador
**Fuente:** Dos instancias de Claude usando superpowers en escenarios de desarrollo reales

---

## Resumen Ejecutivo

Dos instancias de Claude proporcionaron feedback detallado de sesiones de desarrollo reales. Sus comentarios revelan **brechas sistemáticas** en las habilidades actuales que permitieron que se filtraran errores evitables a pesar de seguir las habilidades.

**Perspectiva crítica:** Estos son informes de problemas, no solo propuestas de soluciones. Los problemas son reales; las soluciones necesitan una evaluación cuidadosa.

**Temas clave:**
1. **Brechas de verificación:** Verificamos que las operaciones tengan éxito, pero no que logren los resultados previstos.
2. **Higiene de procesos:** Los procesos en segundo plano se acumulan e interfieren entre los subagentes.
3. **Optimización del contexto:** Los subagentes reciben demasiada información irrelevante.
4. **Falta de auto-reflexión:** No hay un prompt para criticar el propio trabajo antes de la entrega.
5. **Seguridad de los mocks:** Los mocks pueden alejarse de las interfaces sin ser detectados.
6. **Activación de habilidades:** Las habilidades existen pero no se están leyendo ni usando.

---

## Problemas Identificados

### Problema 1: Brecha en la Verificación de Cambios de Configuración

**Qué sucedió:**
- Un subagente probó la "integración con OpenAI".
- Configuró la variable de entorno `OPENAI_API_KEY`.
- Obtuvo respuestas con estado 200.
- Informó que la "integración con OpenAI funciona".
- **PERO** la respuesta contenía `"model": "claude-sonnet-4-20250514"`; en realidad estaba usando Anthropic.

**Causa raíz:**
`verification-before-completion` comprueba que las operaciones tengan éxito, pero no que los resultados reflejen los cambios de configuración previstos.

**Impacto:** Alto. Falsa confianza en las pruebas de integración, los errores llegan a producción.

---

### Problema 2: Acumulación de Procesos en Segundo Plano

**Qué sucedió:**
- Se despacharon múltiples subagentes durante la sesión.
- Cada uno inició procesos de servidor en segundo plano.
- Los procesos se acumularon (más de 4 servidores ejecutándose).
- Los procesos obsoletos seguían vinculados a los puertos.
- Una prueba E2E posterior se conectó al servidor obsoleto con la configuración incorrecta.
- Resultados de prueba confusos o incorrectos.

**Causa raíz:**
Los subagentes no tienen estado; no conocen los procesos iniciados por subagentes anteriores. No hay un protocolo de limpieza.

**Impacto:** Medio-Alto. Las pruebas impactan en el servidor equivocado, falsos positivos/negativos, confusión en la depuración.

---

[... Se continúa con la traducción del resto de los problemas y mejoras propuestas siguiendo el mismo estilo técnico ...]