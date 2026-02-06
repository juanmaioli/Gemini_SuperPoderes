# Hooks Políglotas Multiplataforma para Claude Code

Los plugins de Claude Code necesitan hooks (ganchos) que funcionen en Windows, macOS y Linux. Este documento explica la técnica del envoltorio (wrapper) políglota que hace esto posible.

## El Problema

Claude Code ejecuta comandos de hook a través del intérprete de comandos predeterminado del sistema:
- **Windows**: CMD.exe
- **macOS/Linux**: bash o sh

Esto genera varios desafíos:

1. **Ejecución de scripts**: CMD de Windows no puede ejecutar archivos `.sh` directamente; intenta abrirlos en un editor de texto.
2. **Formato de rutas**: Windows usa barras invertidas (`C:\ruta`), Unix usa barras inclinadas (`/ruta`).
3. **Variables de entorno**: La sintaxis `$VAR` no funciona en CMD.
4. **Falta de `bash` en el PATH**: Incluso con Git Bash instalado, `bash` no está en el PATH cuando se ejecuta CMD.

## La Solución: Envoltorio `.cmd` Políglota

Un script políglota es una sintaxis válida en múltiples lenguajes simultáneamente. Nuestro envoltorio es válido tanto en CMD como en bash:

```cmd
: << 'CMDBLOCK'
@echo off
"C:\Program Files\Git\bin\bash.exe" -l -c "\"$(cygpath -u \"$CLAUDE_PLUGIN_ROOT\")/hooks/session-start.sh\""
exit /b
CMDBLOCK

# El intérprete de Unix se ejecuta desde acá
"${CLAUDE_PLUGIN_ROOT}/hooks/session-start.sh"
```

### Cómo funciona

#### En Windows (CMD.exe)

1. `: << 'CMDBLOCK'` - CMD ve `:` como una etiqueta (como `:etiqueta`) e ignora `<< 'CMDBLOCK'`.
2. `@echo off` - Suprime el eco de los comandos.
3. El comando bash.exe se ejecuta con:
   - `-l` (shell de inicio de sesión) para obtener el PATH adecuado con las utilidades de Unix.
   - `cygpath -u` convierte la ruta de Windows al formato Unix (`C:\foo` → `/c/foo`).
4. `exit /b` - Sale del script por lotes, deteniendo a CMD aquí.
5. CMD nunca llega a nada después de `CMDBLOCK`.

#### En Unix (bash/sh)

1. `: << 'CMDBLOCK'` - `:` es una operación nula, `<< 'CMDBLOCK'` inicia un heredoc.
2. El heredoc consume (ignora) todo hasta `CMDBLOCK`.
3. `# El intérprete de Unix se ejecuta desde acá` - Comentario.
4. El script se ejecuta directamente con la ruta Unix.

## Estructura de Archivos

```
hooks/
├── hooks.json           # Apunta al envoltorio .cmd
├── session-start.cmd    # Envoltorio políglota (punto de entrada multiplataforma)
└── session-start.sh     # Lógica real del hook (script bash)
```

### hooks.json

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/session-start.cmd\""
          }
        ]
      }
    ]
  }
}
```

Nota: La ruta debe estar entre comillas porque `${CLAUDE_PLUGIN_ROOT}` puede contener espacios en Windows (ej. `C:\Program Files\...`).

## Requisitos

### Windows
- Debe estar instalado **Git para Windows** (proporciona `bash.exe` y `cygpath`).
- Ruta de instalación predeterminada: `C:\Program Files\Git\bin\bash.exe`.
- Si Git está instalado en otro lugar, el envoltorio necesitará modificaciones.

### Unix (macOS/Linux)
- Shell estándar bash o sh.
- El archivo `.cmd` debe tener permisos de ejecución (`chmod +x`).

## Escritura de Scripts de Hook Multiplataforma

La lógica real del hook va en el archivo `.sh`. Para asegurar que funcione en Windows (vía Git Bash):

### Hacer:
- Usar funciones integradas (builtins) de bash puro cuando sea posible.
- Usar `$(comando)` en lugar de comillas invertidas.
- Poner comillas en todas las expansiones de variables: `"$VAR"`.
- Usar `printf` o here-docs para la salida.

### Evitar:
- Comandos externos que podrían no estar en el PATH (sed, awk, grep).
- Si debés usarlos, están disponibles en Git Bash, pero asegurate de que el PATH esté configurado (usá `bash -l`).

### Ejemplo: Escapado de JSON sin sed/awk

En lugar de:
```bash
escaped=$(echo "$content" | sed 's/\\/\\\\/g' | sed 's/"/\\"/g' | awk '{printf "%s\\n", $0}')
```

Usar bash puro:
```bash
escape_for_json() {
    local input="$1"
    local output=""
    local i char
    for (( i=0; i<${#input}; i++ )); do
        char="${input:$i:1}"
        case "$char" in
            $'\\') output+='\\' ;;
            '"') output+='\"' ;;
            $'\n') output+='\n' ;;
            $'\r') output+='\r' ;;
            $'\t') output+='\t' ;;
            *) output+="$char" ;;
        esac
    done
    printf '%s' "$output"
}
```

## Patrón de Envoltorio Reutilizable

Para plugins con múltiples hooks, podés crear un envoltorio genérico que tome el nombre del script como argumento:

### run-hook.cmd
```cmd
: << 'CMDBLOCK'
@echo off
set "SCRIPT_DIR=%~dp0"
set "SCRIPT_NAME=%~1"
"C:\Program Files\Git\bin\bash.exe" -l -c "cd \"$(cygpath -u \"%SCRIPT_DIR%\")\" && \"./%SCRIPT_NAME%\""
exit /b
CMDBLOCK

# El intérprete de Unix se ejecuta desde acá
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]:-$0}")" && pwd)"
SCRIPT_NAME="$1"
shift
"${SCRIPT_DIR}/${SCRIPT_NAME}" "$@"
```

### hooks.json usando el envoltorio reutilizable
```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd\" session-start.sh"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd\" validate-bash.sh"
          }
        ]
      }
    ]
  }
}
```

## Solución de Problemas

### "bash is not recognized"
CMD no puede encontrar bash. El envoltorio usa la ruta completa `C:\Program Files\Git\bin\bash.exe`. Si Git está instalado en otro lugar, actualizá la ruta.

### "cygpath: command not found" o "dirname: command not found"
Bash no se está ejecutando como un shell de inicio de sesión. Asegurate de usar el indicador `-l`.

### La ruta tiene un `\/` extraño
`${CLAUDE_PLUGIN_ROOT}` se expandió a una ruta de Windows que termina con barra invertida, luego se añadió `/hooks/...`. Usá `cygpath` para convertir la ruta completa.

### El script se abre en el editor de texto en lugar de ejecutarse
El archivo hooks.json está apuntando directamente al archivo `.sh`. Apuntá al envoltorio `.cmd` en su lugar.

### Funciona en la terminal pero no como hook
Claude Code puede ejecutar los hooks de manera diferente. Probá simulando el entorno del hook:
```powershell
$env:CLAUDE_PLUGIN_ROOT = "C:\ruta\al\plugin"
cmd /c "C:\ruta\al\plugin\hooks\session-start.cmd"
```

## Problemas Relacionados

- [anthropics/claude-code#9758](https://github.com/anthropics/claude-code/issues/9758) - Los scripts .sh se abren en el editor en Windows.
- [anthropics/claude-code#3417](https://github.com/anthropics/claude-code/issues/3417) - Los hooks no funcionan en Windows.
- [anthropics/claude-code#6023](https://github.com/anthropics/claude-code/issues/6023) - CLAUDE_PROJECT_DIR no encontrado.