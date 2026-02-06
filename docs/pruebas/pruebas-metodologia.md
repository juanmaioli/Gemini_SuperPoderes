# Probando Habilidades de Superpowers

Este documento describe cómo probar las habilidades de Superpowers, particularmente las pruebas de integración para habilidades complejas como `subagent-driven-development`.

## Resumen

Probar habilidades que involucran subagentes, flujos de trabajo e interacciones complejas requiere ejecutar sesiones reales de Claude Code en modo "headless" (sin interfaz) y verificar su comportamiento a través de las transcripciones de la sesión.

## Estructura de las Pruebas

```
tests/
├── claude-code/
│   ├── test-helpers.sh                    # Utilidades de prueba compartidas
│   ├── test-subagent-driven-development-integration.sh
│   ├── analyze-token-usage.py             # Herramienta de análisis de tokens
│   └── run-skill-tests.sh                 # Ejecutor de pruebas (si existe)
```

## Ejecución de Pruebas

### Pruebas de Integración

Las pruebas de integración ejecutan sesiones reales de Claude Code con habilidades reales:

```bash
# Ejecutar la prueba de integración de subagent-driven-development
cd tests/claude-code
./test-subagent-driven-development-integration.sh
```

**Nota:** Las pruebas de integración pueden tardar entre 10 y 30 minutos, ya que ejecutan planes de implementación reales con múltiples subagentes.

### Requisitos

- Deben ejecutarse desde el **directorio del plugin de superpowers** (no desde directorios temporales).
- Claude Code debe estar instalado y disponible como el comando `claude`.
- El marketplace de desarrollo local debe estar habilitado: `"superpowers@superpowers-dev": true` en `~/.claude/settings.json`.

## Prueba de Integración: subagent-driven-development

### Qué se prueba

La prueba de integración verifica que la habilidad `subagent-driven-development` funcione correctamente:

1. **Carga del Plan:** Lee el plan una vez al principio.
2. **Texto Completo de la Tarea:** Proporciona descripciones completas de las tareas a los subagentes (no los hace leer archivos).
3. **Auto-revisión:** Asegura que los subagentes realicen una auto-revisión antes de informar.
4. **Orden de Revisión:** Ejecuta la revisión de cumplimiento de especificaciones antes que la de calidad del código.
5. **Bucles de Revisión:** Usa bucles de revisión cuando se encuentran problemas.
6. **Verificación Independiente:** El revisor de especificaciones lee el código de forma independiente, no confía en los informes del implementador.

### Cómo funciona

1. **Configuración:** Crea un proyecto Node.js temporal con un plan de implementación mínimo.
2. **Ejecución:** Ejecuta Claude Code en modo headless con la habilidad.
3. **Verificación:** Analiza la transcripción de la sesión (archivo `.jsonl`) para verificar:
   - Se invocó la herramienta Skill.
   - Se despacharon subagentes (herramienta Task).
   - Se usó TodoWrite para el seguimiento.
   - Se crearon los archivos de implementación.
   - Las pruebas pasan.
   - Los commits de Git muestran el flujo de trabajo adecuado.
4. **Análisis de Tokens:** Muestra el desglose del uso de tokens por subagente.

### Salida de la Prueba

```
========================================
 Prueba de Integración: subagent-driven-development
========================================

Proyecto de prueba: /tmp/tmp.xyz123

=== Pruebas de Verificación ===

Prueba 1: Herramienta Skill invocada...
  [PASÓ] Se invocó la habilidad subagent-driven-development

Prueba 2: Subagentes despachados...
  [PASÓ] 7 subagentes despachados

Prueba 3: Seguimiento de tareas...
  [PASÓ] TodoWrite usado 5 veces

Prueba 6: Verificación de la implementación...
  [PASÓ] src/math.js creado
  [PASÓ] la función add existe
  [PASÓ] la función multiply existe
  [PASÓ] test/math.test.js creado
  [PASÓ] Las pruebas pasan

Prueba 7: Historial de commits de Git...
  [PASÓ] Múltiples commits creados (3 en total)

Prueba 8: Sin funcionalidades extra añadidas...
  [PASÓ] No se añadieron funcionalidades extra

=========================================
 Análisis de Uso de Tokens
=========================================

Desglose de Uso:
----------------------------------------------------------------------------------------------------
Agente           Descripción                          Msgs      Entrada   Salida      Caché     Costo
----------------------------------------------------------------------------------------------------
main            Sesión principal (coordinador)         34         27      3,996  1,213,703 $   4.09
3380c209        implementando Tarea 1: Crear Add         1          2        787     24,989 $   0.09
34b00fde        implementando Tarea 2: Crear Multiply    1          4        644     25,114 $   0.09
3801a732        revisando si una implementación...       1          5        703     25,742 $   0.09
4c142934        haciendo revisión final de código...     1          6        854     25,319 $   0.09
5f017a42        revisor de código. Revisar Tarea 2...    1          6        504     22,949 $   0.08
a6b7fbe4        revisor de código. Revisar Tarea 1...    1          6        515     22,534 $   0.08
f15837c0        revisando si una implementación...       1          6        416     22,485 $   0.07
----------------------------------------------------------------------------------------------------

TOTALES:
  Mensajes totales:         41
  Tokens de entrada:        62
  Tokens de salida:         8,419
  Tokens creación caché:    132,742
  Tokens lectura caché:     1,382,835

  Total entrada (incl caché): 1,515,639
  Tokens totales:             1,524,058

  Costo estimado: $4.67
  (a $3/$15 por M tokens para entrada/salida)

========================================
 Resumen de la Prueba
========================================

ESTADO: PASÓ
```

## Herramienta de Análisis de Tokens

### Uso

Analizá el uso de tokens de cualquier sesión de Claude Code:

```bash
python3 tests/claude-code/analyze-token-usage.py ~/.claude/projects/<directorio-proyecto>/<id-sesion>.jsonl
```

### Encontrar Archivos de Sesión

Las transcripciones de las sesiones se guardan en `~/.claude/projects/` con la ruta del directorio de trabajo codificada:

```bash
# Ejemplo para /Users/jesse/Documents/GitHub/superpowers/superpowers
SESSION_DIR="$HOME/.claude/projects/-Users-jesse-Documents-GitHub-superpowers-superpowers"

# Encontrar sesiones recientes
ls -lt "$SESSION_DIR"/*.jsonl | head -5
```

### Qué muestra

- **Uso de la sesión principal:** Uso de tokens por el coordinador (vos o la instancia principal de Claude).
- **Desglose por subagente:** Cada invocación de Task con:
  - ID del agente.
  - Descripción (extraída del prompt).
  - Conteo de mensajes.
  - Tokens de entrada/salida.
  - Uso de caché.
  - Costo estimado.
- **Totales:** Uso general de tokens y estimación de costo total.

### Comprender la Salida

- **Lecturas de caché altas:** Bueno, significa que el almacenamiento en caché de prompts está funcionando.
- **Tokens de entrada altos en main:** Esperable, el coordinador tiene todo el contexto.
- **Costos similares por subagente:** Esperable, cada uno recibe una complejidad de tarea similar.
- **Costo por tarea:** El rango típico es de $0.05 a $0.15 por subagente, dependiendo de la tarea.

## Solución de Problemas

### Habilidades no cargan

**Problema:** No se encuentra la habilidad al ejecutar pruebas headless.

**Soluciones:**
1. Asegurate de estar ejecutando DESDE el directorio de superpowers: `cd /ruta/a/superpowers && tests/...`
2. Verificá que `~/.claude/settings.json` tenga `"superpowers@superpowers-dev": true` en `enabledPlugins`.
3. Verificá que la habilidad exista en el directorio `skills/`.

### Errores de Permisos

**Problema:** Claude tiene bloqueada la escritura de archivos o el acceso a directorios.

**Soluciones:**
1. Usá la bandera `--permission-mode bypassPermissions`.
2. Usá `--add-dir /ruta/al/directorio/temporal` para otorgar acceso a los directorios de prueba.
3. Verificá los permisos de archivos en los directorios de prueba.

### Tiempos de Espera Agotados (Timeouts)

**Problema:** La prueba tarda demasiado y se agota el tiempo.

**Soluciones:**
1. Aumentá el tiempo de espera: `timeout 1800 claude ...` (30 minutos).
2. Buscá bucles infinitos en la lógica de la habilidad.
3. Revisá la complejidad de las tareas de los subagentes.

### Archivo de Sesión No Encontrado

**Problema:** No se encuentra la transcripción de la sesión tras ejecutar la prueba.

**Soluciones:**
1. Verificá el directorio de proyecto correcto en `~/.claude/projects/`.
2. Usá `find ~/.claude/projects -name "*.jsonl" -mmin -60` para encontrar sesiones recientes.
3. Verificá que la prueba realmente se haya ejecutado (revisá errores en la salida de la prueba).

## Escribir Nuevas Pruebas de Integración

### Plantilla

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$SCRIPT_DIR/test-helpers.sh"

# Crear proyecto de prueba
TEST_PROJECT=$(create_test_project)
trap "cleanup_test_project $TEST_PROJECT" EXIT

# Configurar archivos de prueba...
cd "$TEST_PROJECT"

# Ejecutar Claude con la habilidad
PROMPT="Tu prompt de prueba acá"
cd "$SCRIPT_DIR/../.." && timeout 1800 claude -p "$PROMPT" \
  --allowed-tools=all \
  --add-dir "$TEST_PROJECT" \
  --permission-mode bypassPermissions \
  2>&1 | tee output.txt

# Encontrar y analizar la sesión
WORKING_DIR_ESCAPED=$(echo "$SCRIPT_DIR/../.." | sed 's/\\//-/g' | sed 's/^-//')
SESSION_DIR="$HOME/.claude/projects/$WORKING_DIR_ESCAPED"
SESSION_FILE=$(find "$SESSION_DIR" -name "*.jsonl" -type f -mmin -60 | sort -r | head -1)

# Verificar el comportamiento analizando la transcripción de la sesión
if grep -q '"name":"Skill".*"skill":"nombre-de-tu-habilidad"' "$SESSION_FILE"; then
    echo "[PASÓ] La habilidad fue invocada"
fi

# Mostrar análisis de tokens
python3 "$SCRIPT_DIR/analyze-token-usage.py" "$SESSION_FILE"
```

### Mejores Prácticas

1. **Limpiar siempre:** Usá `trap` para limpiar los directorios temporales.
2. **Analizar transcripciones:** No hagas grep de la salida orientada al usuario; analizá el archivo de sesión `.jsonl`.
3. **Otorgar permisos:** Usá `--permission-mode bypassPermissions` y `--add-dir`.
4. **Ejecutar desde el directorio del plugin:** Las habilidades solo cargan cuando se ejecuta desde el directorio de superpowers.
5. **Mostrar uso de tokens:** Incluí siempre el análisis de tokens para visibilidad de costos.
6. **Probar comportamiento real:** Verificá que se creen archivos reales, que las pruebas pasen y que se realicen los commits.

## Formato de la Transcripción de la Sesión

Las transcripciones de sesión son archivos JSONL (JSON Lines) donde cada línea es un objeto JSON que representa un mensaje o el resultado de una herramienta.

### Campos Clave

```json
{
  "type": "assistant",
  "message": {
    "content": [...],
    "usage": {
      "input_tokens": 27,
      "output_tokens": 3996,
      "cache_read_input_tokens": 1213703
    }
  }
}
```

### Resultados de Herramientas

```json
{
  "type": "user",
  "toolUseResult": {
    "agentId": "3380c209",
    "usage": {
      "input_tokens": 2,
      "output_tokens": 787,
      "cache_read_input_tokens": 24989
    },
    "prompt": "Estás implementando la Tarea 1...",
    "content": [{"type": "text", "text": "..."}]
  }
}
```

El campo `agentId` enlaza con las sesiones de los subagentes, y el campo `usage` contiene el uso de tokens para esa invocación específica del subagente.