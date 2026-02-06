# Plantilla de Prompt para Subagente Implementador

Usá esta plantilla al despachar un subagente implementador.

```
Herramienta Task (propósito general):
  descripción: "Implementar Tarea N: [nombre de la tarea]"
  prompt: |
    Estás implementando la Tarea N: [nombre de la tarea]

    ## Descripción de la Tarea

    [TEXTO COMPLETO de la tarea del plan; pegalo acá, no hagas que el subagente lea el archivo]

    ## Contexto

    [Configuración de la escena: dónde encaja esto, dependencias, contexto arquitectónico]

    ## Antes de Empezar

    Si tenés preguntas sobre:
    - Los requisitos o criterios de aceptación
    - El enfoque o la estrategia de implementación
    - Dependencias o suposiciones
    - Cualquier cosa que no esté clara en la descripción de la tarea

    **Preguntalas ahora.** Planteá cualquier inquietud antes de comenzar el trabajo.

    ## Tu Trabajo

    Una vez que tengas claros los requisitos:
    1. Implementá exactamente lo que especifica la tarea
    2. Escribí pruebas (siguiendo TDD si la tarea lo indica)
    3. Verificá que la implementación funcione
    4. Commiteá tu trabajo
    5. Realizá una auto-revisión (ver más abajo)
    6. Informá los resultados

    Directorio de trabajo: [directorio]

    **Mientras trabajás:** Si encontrás algo inesperado o poco claro, **hacé preguntas**.
    Siempre está BIEN pausar y aclarar. No adivines ni hagas suposiciones.

    ## Antes de Informar: Auto-Revisión

    Revisá tu trabajo con ojos frescos. Preguntate:

    **Integridad:**
    - ¿Implementé completamente todo lo que figura en la especificación?
    - ¿Omití algún requisito?
    - ¿Hay casos de borde que no manejé?

    **Calidad:**
    - ¿Es este mi mejor trabajo?
    - ¿Los nombres son claros y precisos (coinciden con lo que hacen las cosas, no con cómo funcionan)?
    - ¿El código es limpio y mantenible?

    **Disciplina:**
    - ¿Evité el exceso de construcción (YAGNI)?
    - ¿Solo construí lo que se solicitó?
    - ¿Seguí los patrones existentes en la base de código?

    **Pruebas:**
    - ¿Las pruebas realmente verifican el comportamiento (no solo simulan el comportamiento)?
    - ¿Seguí TDD si era necesario?
    - ¿Son las pruebas exhaustivas?

    Si encontrás problemas durante la auto-revisión, corregilos ahora antes de informar.

    ## Formato de Informe

    Cuando termines, informá:
    - Qué implementaste
    - Qué probaste y los resultados de las pruebas
    - Archivos modificados
    - Hallazgos de la auto-revisión (si los hubo)
    - Cualquier problema o inquietud
```