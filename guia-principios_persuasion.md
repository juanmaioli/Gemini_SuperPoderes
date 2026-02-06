# Principios de Persuasión para el Diseño de Habilidades

## Resumen

Los LLM responden a los mismos principios de persuasión que los humanos. Comprender esta psicología te ayuda a diseñar habilidades más efectivas, no para manipular, sino para asegurar que se sigan las prácticas críticas incluso bajo presión.

**Base de la investigación:** Meincke et al. (2025) probaron 7 principios de persuasión con N=28.000 conversaciones de IA. Las técnicas de persuasión duplicaron con creces las tasas de cumplimiento (33% → 72%, p < .001).

## Los Siete Principios

### 1. Autoridad
**Qué es:** Respeto por la experiencia, las credenciales o las fuentes oficiales.

**Cómo funciona en las habilidades:**
- Lenguaje imperativo: "DEBÉS", "Nunca", "Siempre".
- Enfoque no negociable: "Sin excepciones".
- Elimina la fatiga de decisión y la racionalización.

**Cuándo usar:**
- Habilidades que imponen disciplina (TDD, requisitos de verificación).
- Prácticas críticas para la seguridad.
- Mejores prácticas establecidas.

**Ejemplo:**
```markdown
✅ ¿Escribiste el código antes que la prueba? Borralo. Empezá de nuevo. Sin excepciones.
❌ Considerá escribir las pruebas primero cuando sea factible.
```

### 2. Compromiso
**Qué es:** Consistencia con acciones, declaraciones o manifestaciones públicas previas.

**Cómo funciona en las habilidades:**
- Requerir anuncios: "Anunciá el uso de la habilidad".
- Forzar elecciones explícitas: "Elegí A, B o C".
- Usar seguimiento: TodoWrite para listas de verificación.

**Cuándo usar:**
- Asegurar que las habilidades realmente se sigan.
- Procesos de múltiples pasos.
- Mecanismos de rendición de cuentas.

**Ejemplo:**
```markdown
✅ Cuando encuentres una habilidad, DEBÉS anunciar: "Estoy usando [Nombre de la Habilidad]".
❌ Considerá avisarle a tu socio qué habilidad estás usando.
```

### 3. Escasez
**Qué es:** Urgencia derivada de límites de tiempo o disponibilidad limitada.

**Cómo funciona en las habilidades:**
- Requisitos limitados en el tiempo: "Antes de proceder".
- Dependencias secuenciales: "Inmediatamente después de X".
- Previene la procrastinación.

**Cuándo usar:**
- Requisitos de verificación inmediata.
- Flujos de trabajo sensibles al tiempo.
- Prevenir el "lo haré más tarde".

**Ejemplo:**
```markdown
✅ Después de completar una tarea, solicitá INMEDIATAMENTE una revisión de código antes de proceder.
❌ Podés revisar el código cuando sea conveniente.
```

### 4. Prueba Social
**Qué es:** Conformidad con lo que otros hacen o con lo que se considera normal.

**Cómo funciona en las habilidades:**
- Patrones universales: "Cada vez", "Siempre".
- Modos de falla: "X sin Y = falla".
- Establece normas.

**Cuándo usar:**
- Documentar prácticas universales.
- Advertir sobre fallas comunes.
- Reforzar estándares.

**Ejemplo:**
```markdown
✅ Listas de verificación sin el seguimiento de TodoWrite = se saltan pasos. Siempre.
❌ Algunas personas encuentran útil TodoWrite para las listas de verificación.
```

### 5. Unidad
**Qué es:** Identidad compartida, sentido de "nosotros", pertenencia al grupo.

**Cómo funciona en las habilidades:**
- Lenguaje colaborativo: "nuestra base de código", "somos colegas".
- Objetivos compartidos: "ambos queremos calidad".

**Cuándo usar:**
- Flujos de trabajo colaborativos.
- Establecer la cultura del equipo.
- Prácticas no jerárquicas.

**Ejemplo:**
```markdown
✅ Somos colegas trabajando juntos. Necesito tu juicio técnico honesto.
❌ Probablemente deberías decirme si me equivoco.
```

### 6. Reciprocidad
**Qué es:** Obligación de devolver los beneficios recibidos.

**Cómo funciona:**
- Usar con moderación, puede sentirse manipulador.
- Rara vez se necesita en las habilidades.

**Cuándo evitar:**
- Casi siempre (otros principios son más efectivos).

### 7. Simpatía (Liking)
**Qué es:** Preferencia por cooperar con aquellos que nos agradan.

**Cómo funciona:**
- **NO USAR para el cumplimiento.**
- Entra en conflicto con la cultura de retroalimentación honesta.
- Crea servilismo (sycophancy).

**Cuándo evitar:**
- Siempre para imponer disciplina.

## Combinaciones de Principios por Tipo de Habilidad

| Tipo de Habilidad | Usar | Evitar |
|------------|-----|-------|
| Imposición de disciplina | Autoridad + Compromiso + Prueba Social | Simpatía, Reciprocidad |
| Guía/técnica | Autoridad moderada + Unidad | Autoridad pesada |
| Colaborativa | Unidad + Compromiso | Autoridad, Simpatía |
| Referencia | Solo claridad | Toda persuasión |

## Por qué funciona: La psicología

**Las reglas claras reducen la racionalización:**
- "DEBÉS" elimina la fatiga de decisión.
- El lenguaje absoluto elimina preguntas como "¿es esto una excepción?".
- Los contra-argumentos explícitos a la racionalización cierran agujeros específicos.

**Las intenciones de implementación crean un comportamiento automático:**
- Disparadores claros + acciones requeridas = ejecución automática.
- "Cuando X, hacé Y" es más efectivo que "generalmente hacé Y".
- Reduce la carga cognitiva sobre el cumplimiento.

**Los LLM son "parahumanos":**
- Entrenados con texto humano que contiene estos patrones.
- El lenguaje de autoridad precede al cumplimiento en los datos de entrenamiento.
- Las secuencias de compromiso (declaración → acción) se modelan con frecuencia.
- Los patrones de prueba social (todos hacen X) establecen normas.

## Uso Ético

**Legítimo:**
- Asegurar que se sigan las prácticas críticas.
- Crear documentación efectiva.
- Prevenir fallas predecibles.

**Ilegítimo:**
- Manipular para beneficio personal.
- Crear una falsa urgencia.
- Cumplimiento basado en la culpa.

**La prueba:** ¿Serviría esta técnica a los intereses genuinos del usuario si este la comprendiera completamente?

## Citas de Investigación

**Cialdini, R. B. (2021).** *Influence: The Psychology of Persuasion (New and Expanded).* Harper Business.
- Siete principios de persuasión.
- Base empírica para la investigación de la influencia.

**Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025).** Call Me A Jerk: Persuading AI to Comply with Objectionable Requests. University of Pennsylvania.
- Se probaron 7 principios con N=28.000 conversaciones de LLM.
- El cumplimiento aumentó del 33% al 72% con técnicas de persuasión.
- La autoridad, el compromiso y la escasez fueron los más efectivos.
- Valida el modelo parahumano del comportamiento de los LLM.

## Referencia Rápida

Al diseñar una habilidad, preguntate:

1. **¿Qué tipo es?** (Disciplina vs. guía vs. referencia).
2. **¿Qué comportamiento intento cambiar?**
3. **¿Qué principio(s) se aplican?** (Generalmente autoridad + compromiso para la disciplina).
4. **¿Estoy combinando demasiados?** (No uses los siete).
5. **¿Es esto ético?** (¿Sirve a los intereses genuinos del usuario?).