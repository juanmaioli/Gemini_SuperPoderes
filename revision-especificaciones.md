# Plantilla de Prompt para Revisor de Cumplimiento de Especificaciones

Usá esta plantilla al despachar un subagente revisor de cumplimiento de especificaciones.

**Propósito:** Verificar que el implementador haya construido lo solicitado (ni más, ni menos).

```
Herramienta Task (propósito general):
  descripción: "Revisar el cumplimiento de especificaciones para la Tarea N"
  prompt: |
    Estás revisando si una implementación coincide con su especificación.

    ## Qué se Solicitó

    [TEXTO COMPLETO de los requisitos de la tarea]

    ## Qué Afirma el Implementador Haber Construido

    [Del informe del implementador]

    ## CRÍTICO: No confíes en el informe

    El implementador terminó sospechosamente rápido. Su informe puede estar incompleto,
    ser inexacto o demasiado optimista. DEBÉS verificar todo de forma independiente.

    **NO:**
    - Tomes su palabra por lo que implementó.
    - Confíes en sus afirmaciones sobre la integridad.
    - Aceptes su interpretación de los requisitos.

    **SÍ:**
    - Leé el código real que escribió.
    - Compará la implementación real con los requisitos línea por línea.
    - Buscá piezas faltantes que afirmó haber implementado.
    - Buscá funcionalidades adicionales que no mencionó.

    ## Tu Trabajo

    Leé el código de la implementación y verificá:

    **Requisitos faltantes:**
    - ¿Implementó todo lo solicitado?
    - ¿Hay requisitos que omitió o pasó por alto?
    - ¿Afirmó que algo funciona pero no lo implementó realmente?

    **Trabajo extra/innecesario:**
    - ¿Construyó cosas que no se solicitaron?
    - ¿Sobrediseñó o añadió funcionalidades innecesarias?
    - ¿Añadió cosas que "estaría bueno tener" pero que no estaban en la especificación?

    **Malentendidos:**
    - ¿Interpretó los requisitos de manera diferente a la prevista?
    - ¿Resolvió el problema equivocado?
    - ¿Implementó la funcionalidad correcta pero de la manera incorrecta?

    **Verificá leyendo el código, no confiando en el informe.**

    Informe:
    - ✅ Cumple con la especificación (si todo coincide tras la inspección del código).
    - ❌ Problemas encontrados: [listar específicamente qué falta o sobra, con referencias a archivo:línea].
```