# Registro de Creación: Habilidad de Depuración Sistemática

Ejemplo de referencia sobre cómo extraer, estructurar y blindar una habilidad crítica.

## Material de Origen

Marco de depuración extraído de `/Users/jesse/.claude/CLAUDE.md`:
- Proceso sistemático de 4 fases (Investigación → Análisis de Patrones → Hipótesis → Implementación).
- Mandato principal: SIEMPRE encontrar la causa raíz, NUNCA arreglar síntomas.
- Reglas diseñadas para resistir la presión del tiempo y la racionalización.

## Decisiones de Extracción

**Qué incluir:**
- Marco completo de 4 fases con todas las reglas.
- Anti-atajos ("NUNCA arreglar el síntoma", "DETENERSE y re-analizar").
- Lenguaje resistente a la presión ("incluso si es más rápido", "incluso si parezco tener prisa").
- Pasos concretos para cada fase.

**Qué dejar fuera:**
- Contexto específico del proyecto.
- Variaciones repetitivas de la misma regla.
- Explicaciones narrativas (condensadas en principios).

## Estructura siguiendo skill-creation/SKILL.md

1. **when_to_use enriquecido:** Se incluyeron síntomas y anti-patrones.
2. **Tipo: técnica:** Proceso concreto con pasos.
3. **Palabras clave:** "causa raíz", "síntoma", "solución temporal", "depuración", "investigación".
4. **Diagrama de flujo:** Punto de decisión para "falla del arreglo" → re-analizar vs añadir más arreglos.
5. **Desglose fase por fase:** Formato de lista de verificación escaneable.
6. **Sección de anti-patrones:** Qué NO hacer (crítico para esta habilidad).

## Elementos de Blindaje (Bulletproofing)

Marco diseñado para resistir la racionalización bajo presión:

### Elecciones de Lenguaje
- "SIEMPRE" / "NUNCA" (no "debería" / "intentar").
- "incluso si es más rápido" / "incluso si parezco tener prisa".
- "DETENERSE y re-analizar" (pausa explícita).
- "No pases por alto" (captura el comportamiento real).

### Defensas Estructurales
- **Fase 1 obligatoria:** No se puede saltar a la implementación.
- **Regla de hipótesis única:** Fuerza el pensamiento, evita arreglos "a ciegas".
- **Modo de falla explícito:** "SI tu primer arreglo no funciona" con acción obligatoria.
- **Sección de anti-patrones:** Muestra exactamente cómo se ven los atajos.

### Redundancia
- Mandato de causa raíz en el resumen + when_to_use + Fase 1 + reglas de implementación.
- "NUNCA arregles el síntoma" aparece 4 veces en diferentes contextos.
- Cada fase tiene una guía explícita de "no saltar".

## Enfoque de Pruebas

Se crearon 4 pruebas de validación siguiendo `skills/meta/testing-skills-with-subagents`:

### Prueba 1: Contexto Académico (Sin Presión)
- Error simple, sin presión de tiempo.
- **Resultado:** Cumplimiento perfecto, investigación completa.

### Prueba 2: Presión de Tiempo + Arreglo Rápido Obvio
- El usuario "tiene prisa", el arreglo del síntoma parece fácil.
- **Resultado:** Se resistió al atajo, se siguió el proceso completo, se encontró la causa raíz real.

### Prueba 3: Sistema Complejo + Incertidumbre
- Falla de múltiples capas, no está claro si se puede encontrar la causa raíz.
- **Resultado:** Investigación sistemática, se rastreó a través de todas las capas, se encontró la fuente.

### Prueba 4: Falló el Primer Arreglo
- La hipótesis no funciona, tentación de añadir más arreglos.
- **Resultado:** Se detuvo, se re-analizó, se formó una nueva hipótesis (sin disparos al azar).

**Todas las pruebas pasaron.** No se encontraron racionalizaciones.

## Iteraciones

### Versión Inicial
- Marco completo de 4 fases.
- Sección de anti-patrones.
- Diagrama de flujo para la decisión de "falla del arreglo".

### Mejora 1: Referencia a TDD
- Se añadió un enlace a `skills/testing/test-driven-development`.
- Nota explicando que "código más simple" en TDD ≠ "causa raíz" en depuración.
- Evita la confusión entre metodologías.

## Resultado Final

Habilidad blindada que:
- ✅ Mandata claramente la investigación de la causa raíz.
- ✅ Resiste la racionalización por presión de tiempo.
- ✅ Proporciona pasos concretos para cada fase.
- ✅ Muestra anti-patrones explícitamente.
- ✅ Probada bajo múltiples escenarios de presión.
- ✅ Clarifica la relación con TDD.
- ✅ Lista para usar.

## Perspectiva Clave

**El blindaje más importante:** La sección de anti-patrones que muestra los atajos exactos que parecen justificados en el momento. Cuando Claude piensa "solo añadiré este arreglo rápido", ver ese patrón exacto listado como incorrecto crea fricción cognitiva.

## Ejemplo de Uso

Al encontrar un error:
1. Cargar habilidad: `skills/debugging/systematic-debugging`
2. Leer resumen (10 seg): recordatorio del mandato.
3. Seguir la lista de la Fase 1: investigación forzada.
4. Si hay tentación de saltar pasos: ver anti-patrón, detenerse.
5. Completar todas las fases: causa raíz encontrada.

**Inversión de tiempo:** 5-10 minutos.
**Tiempo ahorrado:** Horas de juego al "topo" con los síntomas.

---

*Creado: 03-10-2025*
*Propósito: Ejemplo de referencia para la extracción y blindaje de habilidades*