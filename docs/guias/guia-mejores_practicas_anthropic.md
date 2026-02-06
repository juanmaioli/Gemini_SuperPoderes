# Mejores prácticas para la creación de habilidades (Skills)

> Aprendé a escribir habilidades efectivas que Claude pueda descubrir y usar con éxito.

Las buenas habilidades son concisas, están bien estructuradas y se prueban con un uso real. Esta guía proporciona decisiones prácticas de autoría para ayudarte a escribir habilidades que Claude pueda descubrir y utilizar de manera efectiva.

Para conocer el trasfondo conceptual de cómo funcionan las habilidades, consultá la [descripción general de habilidades](/en/docs/agents-and-tools/agent-skills/overview).

## Principios fundamentales

### La concisión es clave

La [ventana de contexto](https://platform.claude.com/docs/en/build-with-claude/context-windows) es un bien público. Tu habilidad comparte la ventana de contexto con todo lo demás que Claude necesita saber, incluyendo:

* El prompt del sistema.
* El historial de la conversación.
* Los metadatos de otras habilidades.
* Tu solicitud real.

No todos los tokens de tu habilidad tienen un costo inmediato. Al inicio, solo se precargan los metadatos (nombre y descripción) de todas las habilidades. Claude lee `SKILL.md` solo cuando la habilidad se vuelve relevante, y lee archivos adicionales solo cuando es necesario. Sin embargo, ser conciso en `SKILL.md` sigue siendo importante: una vez que Claude lo carga, cada token compite con el historial de la conversación y otro contexto.

**Suposición predeterminada:** Claude ya es muy inteligente.

Solo añadí contexto que Claude aún no tenga. Cuestioná cada fragmento de información:

* "¿Realmente necesita Claude esta explicación?".
* "¿Puedo asumir que Claude ya sabe esto?".
* "¿Este párrafo justifica su costo en tokens?".

**Buen ejemplo: Conciso** (aproximadamente 50 tokens):

````markdown
## Extraer texto de PDF

Usá pdfplumber para la extracción de texto:

```python
import pdfplumber

with pdfplumber.open("archivo.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

**Mal ejemplo: Demasiado verboso** (aproximadamente 150 tokens):

```markdown
## Extraer texto de PDF

Los archivos PDF (Portable Document Format) son un formato de archivo común que contiene
texto, imágenes y otro contenido. Para extraer texto de un PDF, necesitarás
usar una biblioteca. Hay muchas bibliotecas disponibles para el procesamiento de PDF, pero
recomendamos pdfplumber porque es fácil de usar y maneja bien la mayoría de los casos.
Primero, deberás instalarla usando pip. Luego podés usar el código de abajo...
```

La versión concisa asume que Claude sabe qué son los PDF y cómo funcionan las bibliotecas.

### Establecer grados de libertad apropiados

Ajustá el nivel de especificidad a la fragilidad y variabilidad de la tarea.

**Alta libertad** (instrucciones basadas en texto):

Usar cuando:
* Múltiples enfoques son válidos.
* Las decisiones dependen del contexto.
* Las heurísticas guían el enfoque.

Ejemplo:
```markdown
## Proceso de revisión de código

1. Analizar la estructura y organización del código.
2. Buscar posibles errores o casos de borde.
3. Sugerir mejoras de legibilidad y mantenibilidad.
4. Verificar la adherencia a las convenciones del proyecto.
```

**Libertad media** (pseudocódigo o scripts con parámetros):

Usar cuando:
* Existe un patrón preferido.
* Alguna variación es aceptable.
* La configuración afecta el comportamiento.

Ejemplo:
````markdown
## Generar informe

Usá esta plantilla y personalizala según sea necesario:

```python
def generar_informe(datos, formato="markdown", incluir_graficos=True):
    # Procesar datos
    # Generar salida en el formato especificado
    # Opcionalmente incluir visualizaciones
```
````

**Baja libertad** (scripts específicos, pocos o ningún parámetro):

Usar cuando:
* Las operaciones son frágiles y propensas a errores.
* La consistencia es crítica.
* Se debe seguir una secuencia específica.

Ejemplo:
````markdown
## Migración de base de datos

Ejecutá exactamente este script:

```bash
python scripts/migrate.py --verify --backup
```

No modifiques el comando ni añadas banderas adicionales.
````

**Analogía:** Pensá en Claude como un robot explorando un camino:

* **Puente estrecho con acantilados a ambos lados:** Solo hay un camino seguro hacia adelante. Proporcioná barandillas específicas e instrucciones exactas (baja libertad). Ejemplo: migraciones de bases de datos que deben ejecutarse en una secuencia exacta.
* **Campo abierto sin peligros:** Muchos caminos conducen al éxito. Proporcioná una dirección general y confiá en que Claude encontrará la mejor ruta (alta libertad). Ejemplo: revisiones de código donde el contexto determina el mejor enfoque.

### Probar con todos los modelos que planees usar

Las habilidades actúan como adiciones a los modelos, por lo que su efectividad depende del modelo subyacente. Probá tu habilidad con todos los modelos con los que planees usarla.

**Consideraciones de prueba por modelo:**

* **Claude Haiku** (rápido, económico): ¿La habilidad proporciona suficiente guía?
* **Claude Sonnet** (equilibrado): ¿La habilidad es clara y eficiente?
* **Claude Opus** (razonamiento potente): ¿La habilidad evita explicar de más?

Lo que funciona perfectamente para Opus podría necesitar más detalle para Haiku. Si planeás usar tu habilidad en varios modelos, buscá instrucciones que funcionen bien con todos ellos.

## Estructura de la habilidad

<Note>
  **Frontmatter YAML:** El frontmatter de SKILL.md admite dos campos:

  * `name`: Nombre de la habilidad legible por humanos (máximo 64 caracteres).
  * `description`: Descripción de una sola línea de lo que hace la habilidad y cuándo usarla (máximo 1024 caracteres).

  Para obtener detalles completos sobre la estructura de la habilidad, consultá la [descripción general de habilidades](/en/docs/agents-and-tools/agent-skills/overview#skill-structure).
</Note>

### Convenciones de nomenclatura

Usá patrones de nomenclatura consistentes para que las habilidades sean más fáciles de referenciar y debatir. Recomendamos usar la **forma de gerundio** (verbo + -ndo) para los nombres de las habilidades, ya que describe claramente la actividad o capacidad que proporciona la habilidad.

**Buenos ejemplos de nombres (forma de gerundio):**

* "Procesando PDF"
* "Analizando hojas de cálculo"
* "Gestionando bases de datos"
* "Probando código"
* "Escribiendo documentación"

**Alternativas aceptables:**

* Frases nominales: "Procesamiento de PDF", "Análisis de hojas de cálculo".
* Orientado a la acción: "Procesar PDF", "Analizar hojas de cálculo".

**Evitar:**

* Nombres vagos: "Ayudante", "Utils", "Herramientas".
* Demasiado genéricos: "Documentos", "Datos", "Archivos".
* Patrones inconsistentes dentro de tu colección de habilidades.

### Escritura de descripciones efectivas

El campo `description` permite el descubrimiento de habilidades y debe incluir tanto qué hace la habilidad como cuándo usarla.

<Warning>
  **Escribí siempre en tercera persona.** La descripción se inyecta en el prompt del sistema, y un punto de vista inconsistente puede causar problemas de descubrimiento.

  * **Bien:** "Procesa archivos Excel y genera informes".
  * **Evitar:** "Puedo ayudarte a procesar archivos Excel".
  * **Evitar:** "Podés usar esto para procesar archivos Excel".
</Warning>

**Sé específico e incluí términos clave.** Incluí tanto lo que hace la habilidad como disparadores/contextos específicos de cuándo usarla.

Cada habilidad tiene exactamente un campo de descripción. La descripción es crítica para la selección de la habilidad: Claude la usa para elegir la habilidad correcta de entre potencialmente más de 100 disponibles. Tu descripción debe proporcionar suficiente detalle para que Claude sepa cuándo seleccionar esta habilidad, mientras que el resto de `SKILL.md` proporciona los detalles de implementación.

Ejemplos efectivos:

**Habilidad de Procesamiento de PDF:**
```yaml
description: Extrae texto y tablas de archivos PDF, completa formularios, combina documentos. Usar al trabajar con archivos PDF o cuando el usuario mencione PDF, formularios o extracción de documentos.
```

**Habilidad de Análisis de Excel:**
```yaml
description: Analiza hojas de cálculo de Excel, crea tablas dinámicas, genera gráficos. Usar al analizar archivos de Excel, hojas de cálculo, datos tabulares o archivos .xlsx.
```

**Habilidad de Ayudante de Commit de Git:**
```yaml
description: Genera mensajes de commit descriptivos analizando los diffs de git. Usar cuando el usuario pida ayuda para escribir mensajes de commit o para revisar cambios en el área de preparación (staged).
```

Evitá descripciones vagas como estas:
```yaml
description: Ayuda con documentos
```
```yaml
description: Procesa datos
```
```yaml
description: Hace cosas con archivos
```

### Patrones de divulgación progresiva

`SKILL.md` sirve como una visión general que apunta a Claude hacia materiales detallados según sea necesario, como un índice en una guía de bienvenida. Para una explicación de cómo funciona la divulgación progresiva, consultá [Cómo funcionan las habilidades](/en/docs/agents-and-tools/agent-skills/overview#how-skills-work).

**Guía práctica:**

* Mantené el cuerpo de `SKILL.md` por debajo de las 500 líneas para un rendimiento óptimo.
* Dividí el contenido en archivos separados cuando te acerques a este límite.
* Usá los patrones a continuación para organizar instrucciones, código y recursos de manera efectiva.

#### Visión general visual: De lo simple a lo complejo

Una habilidad básica comienza con solo un archivo `SKILL.md` que contiene metadatos e instrucciones. A medida que tu habilidad crece, podés agrupar contenido adicional que Claude cargará solo cuando sea necesario.

La estructura completa del directorio de la habilidad podría verse así:

```
pdf/
├── SKILL.md              # Instrucciones principales (cargadas al dispararse)
├── FORMS.md              # Guía para completar formularios (cargada según sea necesario)
├── reference.md          # Referencia de API (cargada según sea necesario)
├── ejemplos.md           # Ejemplos de uso (cargados según sea necesario)
└── scripts/
    ├── analyze_form.py   # Script de utilidad (ejecutado, no cargado)
    ├── fill_form.py      # Script para completar formularios
    └── validate.py       # Script de validación
```

#### Patrón 1: Guía de alto nivel con referencias

````markdown
---
name: Procesamiento de PDF
description: Extrae texto y tablas de archivos PDF, completa formularios y combina documentos. Usar al trabajar con archivos PDF o cuando el usuario mencione PDF, formularios o extracción de documentos.
---

# Procesamiento de PDF

## Inicio rápido

Extraer texto con pdfplumber:
```python
import pdfplumber
with pdfplumber.open("archivo.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

## Funcionalidades avanzadas

**Completado de formularios**: Ver [FORMS.md](FORMS.md) para la guía completa.
**Referencia de API**: Ver [REFERENCE.md](REFERENCE.md) para todos los métodos.
**Ejemplos**: Ver [EXAMPLES.md](EXAMPLES.md) para patrones comunes.
````

Claude carga FORMS.md, REFERENCE.md o EXAMPLES.md solo cuando es necesario.

#### Patrón 2: Organización por dominio específico

Para habilidades con múltiples dominios, organizá el contenido por dominio para evitar cargar contexto irrelevante. Cuando un usuario pregunta por métricas de ventas, Claude solo necesita leer los esquemas relacionados con ventas, no los datos de finanzas o marketing. Esto mantiene bajo el uso de tokens y el contexto enfocado.

```
bigquery-skill/
├── SKILL.md (resumen y navegación)
└── reference/
    ├── finance.md (ingresos, métricas de facturación)
    ├── sales.md (oportunidades, pipeline)
    ├── product.md (uso de API, funcionalidades)
    └── marketing.md (campañas, atribución)
```

````markdown
# Análisis de Datos en BigQuery

## Conjuntos de datos disponibles

**Finanzas**: Ingresos, ARR, facturación → Ver [reference/finance.md](reference/finance.md)
**Ventas**: Oportunidades, pipeline, cuentas → Ver [reference/sales.md](reference/sales.md)
**Producto**: Uso de API, funcionalidades, adopción → Ver [reference/product.md](reference/product.md)
**Marketing**: Campañas, atribución, correo electrónico → Ver [reference/marketing.md](reference/marketing.md)

## Búsqueda rápida

Encontrá métricas específicas usando grep:

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
grep -i "api usage" reference/product.md
```
````

#### Patrón 3: Detalles condicionales

Mostrar contenido básico, enlazar a contenido avanzado:

```markdown
# Procesamiento de DOCX

## Creación de documentos

Usá docx-js para documentos nuevos. Ver [DOCX-JS.md](DOCX-JS.md).

## Edición de documentos

Para ediciones simples, modificá el XML directamente.

**Para cambios revisados**: Ver [REDLINING.md](REDLINING.md)
**Para detalles de OOXML**: Ver [OOXML.md](OOXML.md)
```

### Evitá las referencias profundamente anidadas

Claude puede leer archivos parcialmente cuando se referencian desde otros archivos referenciados. Al encontrar referencias anidadas, Claude podría usar comandos como `head -100` para previsualizar el contenido en lugar de leer los archivos completos, lo que resulta en información incompleta.

**Mantené las referencias a un nivel de profundidad desde SKILL.md.** Todos los archivos de referencia deben enlazarse directamente desde `SKILL.md` para asegurar que Claude lea los archivos completos cuando sea necesario.

**Mal ejemplo: Demasiada profundidad:**
```markdown
# SKILL.md
Ver [advanced.md](advanced.md)...

# advanced.md
Ver [details.md](details.md)...

# details.md
Acá está la información real...
```

**Buen ejemplo: Un nivel de profundidad:**
```markdown
# SKILL.md

**Uso básico**: [instrucciones en SKILL.md]
**Funcionalidades avanzadas**: Ver [advanced.md](advanced.md)
**Referencia de API**: Ver [reference.md](reference.md)
**Ejemplos**: Ver [examples.md](examples.md)
```

### Estructurá los archivos de referencia largos con un índice

Para los archivos de referencia de más de 100 líneas, incluí un índice al principio. Esto asegura que Claude pueda ver todo el alcance de la información disponible incluso cuando previsualiza con lecturas parciales.

Claude podrá entonces leer el archivo completo o saltar a secciones específicas según sea necesario.

## Flujos de trabajo y bucles de retroalimentación

### Usá flujos de trabajo para tareas complejas

Dividí las operaciones complejas en pasos secuenciales claros. Para flujos de trabajo particularmente complejos, proporcioná una lista de verificación que Claude pueda copiar en su respuesta e ir marcando a medida que progresa.

**Ejemplo 1: Flujo de trabajo de síntesis de investigación** (para habilidades sin código):

````markdown
## Flujo de trabajo de síntesis de investigación

Copiá esta lista de verificación y hacé el seguimiento de tu progreso:

```
Progreso de la Investigación:
- [ ] Paso 1: Leer todos los documentos fuente
- [ ] Paso 2: Identificar temas clave
- [ ] Paso 3: Contrastar afirmaciones
- [ ] Paso 4: Crear un resumen estructurado
- [ ] Paso 5: Verificar citas
```

**Paso 1: Leer todos los documentos fuente**
Revisá cada documento en el directorio `sources/`. Tomá nota de los argumentos principales y las pruebas que los respaldan.

... [restaurar pasos restantes]
````

Este ejemplo muestra cómo se aplican los flujos de trabajo a tareas de análisis que no requieren código. El patrón de lista de verificación funciona para cualquier proceso complejo de varios pasos.

**Ejemplo 2: Flujo de trabajo para completar formularios PDF** (para habilidades con código):

````markdown
## Flujo de trabajo para completar formularios PDF

Copiá esta lista de verificación e id marcando los ítems a medida que los completás:

```
Progreso de la Tarea:
- [ ] Paso 1: Analizar el formulario (ejecutar analyze_form.py)
- [ ] Paso 2: Crear el mapeo de campos (editar fields.json)
- [ ] Paso 3: Validar el mapeo (ejecutar validate_fields.py)
- [ ] Paso 4: Completar el formulario (ejecutar fill_form.py)
- [ ] Paso 5: Verificar la salida (ejecutar verify_output.py)
```

... [restaurar pasos restantes]
````

Los pasos claros evitan que Claude se salte validaciones críticas.

### Implementar bucles de retroalimentación

**Patrón común:** Ejecutar validador → corregir errores → repetir.
Este patrón mejora enormemente la calidad de la salida.

**Ejemplo 1: Cumplimiento de la guía de estilo** (para habilidades sin código):
```markdown
## Proceso de revisión de contenido

1. Redactá tu contenido siguiendo las pautas de STYLE_GUIDE.md.
2. Revisá contra la lista de verificación:
   - Comprobá la consistencia de la terminología.
   - Verificá que los ejemplos sigan el formato estándar.
   - Confirmá que todas las secciones requeridas estén presentes.
3. Si encontrás problemas:
   - Tomá nota de cada problema con la referencia a la sección específica.
   - Revisá el contenido.
   - Revisá la lista de verificación nuevamente.
4. Solo procedé cuando se cumplan todos los requisitos.
5. Finalizá y guardá el documento.
```

Este ejemplo muestra el patrón de bucle de validación usando documentos de referencia.

**Ejemplo 2: Proceso de edición de documentos** (para habilidades con código):
```markdown
## Proceso de edición de documentos

1. Realizá tus ediciones en `word/document.xml`.
2. **Validá inmediatamente**: `python ooxml/scripts/validate.py directorio_desempaquetado/`.
3. Si la validación falla:
   - Revisá cuidadosamente el mensaje de error.
   - Corregí los problemas en el XML.
   - Ejecutá la validación de nuevo.
4. **Solo procedé cuando la validación pase.**
5. Reensamblá: `python ooxml/scripts/pack.py directorio_desempaquetado/ salida.docx`.
6. Probá el documento de salida.
```

El bucle de validación captura los errores tempranamente.

## Pautas de contenido

### Evitá la información sensible al tiempo

No incluyas información que quedará desactualizada:

**Mal ejemplo: Sensible al tiempo** (se volverá incorrecto):
```markdown
Si estás haciendo esto antes de agosto de 2025, usá la API antigua.
Después de agosto de 2025, usá la nueva API.
```

**Buen ejemplo** (usá la sección de "patrones antiguos"):
```markdown
## Método actual
Usá el endpoint de la API v2: `api.example.com/v2/messages`

## Patrones antiguos
<details>
<summary>API v1 heredada (obsoleta en 08/2025)</summary>
La API v1 usaba: `api.example.com/v1/messages`
Este endpoint ya no está soportado.
</details>
```

### Usá una terminología consistente

Elegí un término y usalo en toda la habilidad:

**Bien - Consistente:**
* Siempre "endpoint de la API".
* Siempre "campo".
* Siempre "extraer".

**Evitar - Inconsistente:**
* Mezclar "endpoint de la API", "URL", "ruta de la API", "path".
* Mezclar "campo", "caja", "elemento", "control".
* Mezclar "extraer", "sacar", "obtener", "recuperar".

## Patrones comunes

### Patrón de plantilla

Proporcioná plantillas para el formato de salida.

````markdown
## Estructura del informe

SIEMPRE usá esta estructura de plantilla exacta:

```markdown
# [Título del Análisis]

## Resumen ejecutivo
[Resumen de un párrafo de los hallazgos clave]

## Hallazgos clave
- Hallazgo 1 con datos de respaldo
- Hallazgo 2 con datos de respaldo
- Hallazgo 3 con datos de respaldo

## Recomendaciones
1. Recomendación accionable específica
2. Recomendación accionable específica
```
````

### Patrón de ejemplos

Para habilidades donde la calidad de la salida depende de ver ejemplos, proporcioná pares de entrada/salida:

````markdown
## Formato de mensaje de commit

Generá mensajes de commit siguiendo estos ejemplos:

**Ejemplo 1:**
Entrada: Se añadió la autenticación de usuario con tokens JWT.
Salida:
```
feat(auth): implementar autenticación basada en JWT

Añadir endpoint de login y middleware de validación de tokens
```

... [más ejemplos]

Seguí este estilo: tipo(alcance): descripción breve, luego explicación detallada.
````

### Patrón de flujo de trabajo condicional

Guía a Claude a través de los puntos de decisión:

```markdown
## Flujo de trabajo de modificación de documentos

1. Determiná el tipo de modificación:

   **¿Creando contenido nuevo?** → Seguí el "Flujo de trabajo de creación" a continuación.
   **¿Editando contenido existente?** → Seguí el "Flujo de trabajo de edición" a continuación.

2. Flujo de trabajo de creación:
   - Usar la biblioteca docx-js.
   - Construir el documento desde cero.
   - Exportar al formato .docx.

3. Flujo de trabajo de edición:
   - Desempaquetar el documento existente.
   - Modificar el XML directamente.
   - Validar tras cada cambio.
   - Volver a empaquetar al terminar.
```

## Evaluación e iteración

### Construir las evaluaciones primero

**Creá las evaluaciones ANTES de escribir documentación extensa.** Esto asegura que tu habilidad resuelva problemas reales en lugar de documentar problemas imaginarios.

**Desarrollo guiado por evaluación:**

1. **Identificar brechas:** Ejecutá a Claude en tareas representativas sin una habilidad. Documentá las fallas específicas o la falta de contexto.
2. **Crear evaluaciones:** Construí tres escenarios que pongan a prueba esas brechas.
3. **Establecer una línea base:** Medí el rendimiento de Claude sin la habilidad.
4. **Escribir instrucciones mínimas:** Creá el contenido justo para cerrar las brechas y pasar las evaluaciones.
5. **Iterar:** Ejecutá las evaluaciones, comparalas con la línea base y refinalas.

Este enfoque asegura que estés resolviendo problemas reales.

### Desarrollar habilidades de forma iterativa con Claude

El proceso de desarrollo de habilidades más efectivo involucra al propio Claude. Trabajá con una instancia de Claude ("Claude A") para crear una habilidad que será usada por otras instancias ("Claude B").

1. **Completar una tarea sin una habilidad**: Trabajá en un problema con Claude A usando el prompting normal.
2. **Identificar el patrón reutilizable**: Tras completar la tarea, identificá qué contexto proporcionaste que sería útil para tareas futuras similares.
3. **Pedirle a Claude A que cree una habilidad**: "Creá una habilidad que capture este patrón de análisis de BigQuery que acabamos de usar. Incluí los esquemas de las tablas, las convenciones de nomenclatura y la regla sobre el filtrado de cuentas de prueba".
4. **Revisar la concisión**: Verificá que Claude A no haya añadido explicaciones innecesarias.
5. **Mejorar la arquitectura de la información**: Pedile a Claude A que organice el contenido de manera más efectiva.
6. **Probar en tareas similares**: Usá la habilidad con Claude B (una instancia fresca con la habilidad cargada) en casos de uso relacionados.
7. **Iterar basado en la observación**: Si Claude B tiene dificultades o pasa algo por alto, volvé a Claude A con los detalles.

### Observar cómo navega Claude por las habilidades

Prestá atención a cómo Claude usa realmente las habilidades en la práctica:
* **Rutas de exploración inesperadas.**
* **Conexiones perdidas (referencias que no sigue).**
* **Dependencia excesiva de ciertas secciones.**
* **Contenido ignorado.**

## Avanzado: Habilidades con código ejecutable

### Resolver, no "patear" el problema

Al escribir scripts para habilidades, manejá las condiciones de error en lugar de "patearle" el problema a Claude.

**Buen ejemplo: Manejar los errores explícitamente:**
```python
def process_file(path):
    """Procesa un archivo, creándolo si no existe."""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # Crear archivo con contenido predeterminado en lugar de fallar
        print(f"Archivo {path} no encontrado, creando predeterminado")
        with open(path, 'w') as f:
            f.write('')
        return ''
    # ...
```

Los parámetros de configuración también deben estar justificados y documentados para evitar "constantes vudú".

### Proporcionar scripts de utilidad

Incluso si Claude pudiera escribir un script, los scripts ya preparados ofrecen ventajas:
* Más confiables que el código generado.
* Ahorran tokens (no hace falta incluir el código en el contexto).
* Ahorran tiempo (no se requiere la generación de código).
* Aseguran la consistencia.

### Crear salidas intermedias verificables

El patrón "planificar-validar-ejecutar" captura los errores tempranamente al hacer que Claude cree primero un plan en un formato estructurado y luego lo valide con un script antes de ejecutarlo.

**Por qué funciona este patrón:**
* **Captura los errores temprano.**
* **Es verificable por máquina.**
* **Planificación reversible** (Claude puede iterar el plan sin tocar los originales).
* **Depuración clara** (los mensajes de error apuntan a problemas específicos).

## Anti-patrones a evitar

### Evitá las rutas al estilo Windows

Usá siempre barras inclinadas (forward slashes) en las rutas de archivos, incluso en Windows:
* ✓ **Bien**: `scripts/helper.py`, `reference/guide.md`
* ✗ **Evitar**: `scripts\helper.py`, `reference\guide.md`

Las rutas al estilo Unix funcionan en todas las plataformas.

### Evitá ofrecer demasiadas opciones

No presentes múltiples enfoques a menos que sea necesario. Proporcioná un enfoque predeterminado.

## Lista de verificación para habilidades efectivas

Antes de compartir una habilidad, verificá:

### Calidad principal
* [ ] La descripción es específica e incluye términos clave.
* [ ] La descripción incluye qué hace y cuándo usarla.
* [ ] El cuerpo de `SKILL.md` tiene menos de 500 líneas.
* [ ] Los detalles adicionales están en archivos separados.
* [ ] Sin información sensible al tiempo.
* [ ] Terminología consistente.
* [ ] Ejemplos concretos.
* [ ] Referencias de archivos a un nivel de profundidad.
* [ ] Divulgación progresiva.
* [ ] Flujos de trabajo con pasos claros.

### Código y scripts
* [ ] Los scripts resuelven problemas, no los patean.
* [ ] Manejo de errores explícito y útil.
* [ ] Sin constantes vudú.
* [ ] Paquetes requeridos listados.
* [ ] Sin rutas de Windows.
* [ ] Pasos de validación/verificación incluidos.

### Pruebas
* [ ] Al menos tres evaluaciones creadas.
* [ ] Probado con Haiku, Sonnet y Opus.
* [ ] Probado con escenarios de uso real.