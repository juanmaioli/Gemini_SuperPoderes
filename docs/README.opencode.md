# Superpowers para OpenCode

Guía completa para usar Superpowers con [OpenCode.ai](https://opencode.ai).

## Instalación Rápida

Dile a OpenCode:

```
Clone https://github.com/obra/superpowers to ~/.config/opencode/superpowers, then create directory ~/.config/opencode/plugins, then symlink ~/.config/opencode/superpowers/.opencode/plugins/superpowers.js to ~/.config/opencode/plugins/superpowers.js, then symlink ~/.config/opencode/superpowers/skills to ~/.config/opencode/skills/superpowers, then restart opencode.
```

## Instalación Manual

### Requisitos Previos

- [OpenCode.ai](https://opencode.ai) instalado
- Git instalado

### macOS / Linux

```bash
# 1. Instalar Superpowers (o actualizar existente)
if [ -d ~/.config/opencode/superpowers ]; then
  cd ~/.config/opencode/superpowers && git pull
else
  git clone https://github.com/obra/superpowers.git ~/.config/opencode/superpowers
fi

# 2. Crear directorios
mkdir -p ~/.config/opencode/plugins ~/.config/opencode/skills

# 3. Eliminar enlaces simbólicos/directorios antiguos si existen
rm -f ~/.config/opencode/plugins/superpowers.js
rm -rf ~/.config/opencode/skills/superpowers

# 4. Crear enlaces simbólicos
ln -s ~/.config/opencode/superpowers/.opencode/plugins/superpowers.js ~/.config/opencode/plugins/superpowers.js
ln -s ~/.config/opencode/superpowers/skills ~/.config/opencode/skills/superpowers

# 5. Reiniciar OpenCode
```

#### Verificar Instalación

```bash
ls -l ~/.config/opencode/plugins/superpowers.js
ls -l ~/.config/opencode/skills/superpowers
```

Ambos deben mostrar enlaces simbólicos apuntando al directorio de superpowers.

### Windows

**Requisitos Previos:**
- Git instalado
- Ya sea el **Modo de Desarrollador** activado O **privilegios de Administrador**
  - Windows 10: Configuración → Actualización y seguridad → Para programadores
  - Windows 11: Configuración → Sistema → Para programadores

Elige tu terminal a continuación: [Símbolo del sistema](#símbolo-del-sistema) | [PowerShell](#powershell) | [Git Bash](#git-bash)

#### Símbolo del sistema

Ejecutar como Administrador, o con el Modo de Desarrollador activado:

```cmd
:: 1. Instalar Superpowers
git clone https://github.com/obra/superpowers.git "%USERPROFILE%\.config\opencode\superpowers"

:: 2. Crear directorios
mkdir "%USERPROFILE%\.config\opencode\plugins" 2>nul
mkdir "%USERPROFILE%\.config\opencode\skills" 2>nul

:: 3. Eliminar enlaces existentes (seguro para reinstalaciones)
del "%USERPROFILE%\.config\opencode\plugins\superpowers.js" 2>nul
rmdir "%USERPROFILE%\.config\opencode\skills\superpowers" 2>nul

:: 4. Crear enlace simbólico del plugin (requiere Modo Desarrollador o Admin)
mklink "%USERPROFILE%\.config\opencode\plugins\superpowers.js" "%USERPROFILE%\.config\opencode\superpowers\.opencode\plugins\superpowers.js"

:: 5. Crear unión de habilidades (funciona sin privilegios especiales)
mklink /J "%USERPROFILE%\.config\opencode\skills\superpowers" "%USERPROFILE%\.config\opencode\superpowers\skills"

:: 6. Reiniciar OpenCode
```

#### PowerShell

Ejecutar como Administrador, o con el Modo de Desarrollador activado:

```powershell
# 1. Instalar Superpowers
git clone https://github.com/obra/superpowers.git "$env:USERPROFILE\.config\opencode\superpowers"

# 2. Crear directorios
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\plugins"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\skills"

# 3. Eliminar enlaces existentes (seguro para reinstalaciones)
Remove-Item "$env:USERPROFILE\.config\opencode\plugins\superpowers.js" -Force -ErrorAction SilentlyContinue
Remove-Item "$env:USERPROFILE\.config\opencode\skills\superpowers" -Force -ErrorAction SilentlyContinue

# 4. Crear enlace simbólico del plugin (requiere Modo Desarrollador o Admin)
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.config\opencode\plugins\superpowers.js" -Target "$env:USERPROFILE\.config\opencode\superpowers\.opencode\plugins\superpowers.js"

# 5. Crear unión de habilidades (funciona sin privilegios especiales)
New-Item -ItemType Junction -Path "$env:USERPROFILE\.config\opencode\skills\superpowers" -Target "$env:USERPROFILE\.config\opencode\superpowers\skills"

# 6. Reiniciar OpenCode
```

#### Git Bash

Nota: El comando `ln` nativo de Git Bash copia archivos en lugar de crear enlaces simbólicos. Usa `cmd //c mklink` en su lugar (el `//c` es sintaxis de Git Bash para `/c`).

```bash
# 1. Instalar Superpowers
git clone https://github.com/obra/superpowers.git ~/.config/opencode/superpowers

# 2. Crear directorios
mkdir -p ~/.config/opencode/plugins ~/.config/opencode/skills

# 3. Eliminar enlaces existentes (seguro para reinstalaciones)
rm -f ~/.config/opencode/plugins/superpowers.js 2>/dev/null
rm -rf ~/.config/opencode/skills/superpowers 2>/dev/null

# 4. Crear enlace simbólico del plugin (requiere Modo Desarrollador o Admin)
cmd //c "mklink \"$(cygpath -w ~/.config/opencode/plugins/superpowers.js)\" \"$(cygpath -w ~/.config/opencode/superpowers/.opencode/plugins/superpowers.js)\""

# 5. Crear unión de habilidades (funciona sin privilegios especiales)
cmd //c "mklink /J \"$(cygpath -w ~/.config/opencode/skills/superpowers)\" \"$(cygpath -w ~/.config/opencode/superpowers/skills)\""

# 6. Reiniciar OpenCode
```

#### Usuarios de WSL

Si ejecutas OpenCode dentro de WSL, utiliza las instrucciones de [macOS / Linux](#macos--linux).

#### Verificar Instalación

**Símbolo del sistema:**
```cmd
dir /AL "%USERPROFILE%\.config\opencode\plugins"
dir /AL "%USERPROFILE%\.config\opencode\skills"
```

**PowerShell:**
```powershell
Get-ChildItem "$env:USERPROFILE\.config\opencode\plugins" | Where-Object { $_.LinkType }
Get-ChildItem "$env:USERPROFILE\.config\opencode\skills" | Where-Object { $_.LinkType }
```

Busca `<SYMLINK>` o `<JUNCTION>` en la salida.

#### Solución de problemas en Windows

**Error "No tiene privilegios suficientes":**
- Activa el Modo de Desarrollador en la configuración de Windows, O
- Haz clic derecho en tu terminal → "Ejecutar como administrador"

**"No se puede crear un archivo cuando ya existe":**
- Ejecuta primero los comandos de eliminación (paso 3) y luego reintenta.

**Los enlaces simbólicos no funcionan tras clonar con git:**
- Ejecuta `git config --global core.symlinks true` y vuelve a clonar.

## Uso

### Buscar Habilidades

Usa la herramienta nativa `skill` de OpenCode para listar todas las habilidades disponibles:

```
use skill tool to list skills
```

### Cargar una Habilidad

Usa la herramienta nativa `skill` de OpenCode para cargar una habilidad específica:

```
use skill tool to load superpowers/brainstorming
```

### Habilidades Personales

Crea tus propias habilidades en `~/.config/opencode/skills/`:

```bash
mkdir -p ~/.config/opencode/skills/mi-habilidad
```

Crea `~/.config/opencode/skills/mi-habilidad/SKILL.md`:

```markdown
---
name: mi-habilidad
description: Usar cuando [condición] - [qué hace]
---

# Mi Habilidad

[Contenido de tu habilidad aquí]
```

### Habilidades del Proyecto

Crea habilidades específicas del proyecto en tu proyecto de OpenCode:

```bash
# En tu proyecto de OpenCode
mkdir -p .opencode/skills/mi-habilidad-proyecto
```

Crea `.opencode/skills/mi-habilidad-proyecto/SKILL.md`:

```markdown
---
name: mi-habilidad-proyecto
description: Usar cuando [condición] - [qué hace]
---

# Mi Habilidad de Proyecto

[Contenido de tu habilidad aquí]
```

## Ubicaciones de Habilidades

OpenCode descubre habilidades en estas ubicaciones:

1. **Habilidades del proyecto** (`.opencode/skills/`) - Prioridad más alta
2. **Habilidades personales** (`~/.config/opencode/skills/`)
3. **Habilidades de Superpowers** (`~/.config/opencode/skills/superpowers/`) - vía enlace simbólico

## Características

### Inyección Automática de Contexto

El plugin inyecta automáticamente el contexto de superpowers mediante el gancho (hook) `experimental.chat.system.transform`. Esto añade el contenido de la habilidad "using-superpowers" al prompt del sistema en cada solicitud.

### Integración Nativa con Habilidades

Superpowers utiliza la herramienta nativa `skill` de OpenCode para el descubrimiento y carga de habilidades. Las habilidades están vinculadas mediante enlaces simbólicos en `~/.config/opencode/skills/superpowers/` para que aparezcan junto a tus habilidades personales y de proyecto.

### Mapeo de Herramientas

Las habilidades escritas para Claude Code se adaptan automáticamente para OpenCode. El bootstrap proporciona instrucciones de mapeo:

- `TodoWrite` → `update_plan`
- `Task` con subagentes → Sistema `@mention` de OpenCode
- Herramienta `Skill` → Herramienta nativa `skill` de OpenCode
- Operaciones de archivos → Herramientas nativas de OpenCode

## Arquitectura

### Estructura del Plugin

**Ubicación:** `~/.config/opencode/superpowers/.opencode/plugins/superpowers.js`

**Componentes:**
- Hook `experimental.chat.system.transform` para la inyección del bootstrap.
- Lee e inyecta el contenido de la habilidad "using-superpowers".

### Habilidades

**Ubicación:** `~/.config/opencode/skills/superpowers/` (enlace simbólico a `~/.config/opencode/superpowers/skills/`)

Las habilidades son descubiertas por el sistema nativo de habilidades de OpenCode. Cada habilidad tiene un archivo `SKILL.md` con frontmatter YAML.

## Actualización

```bash
cd ~/.config/opencode/superpowers
git pull
```

Reinicia OpenCode para cargar las actualizaciones.

## Solución de Problemas

### El plugin no carga

1. Verifica que el plugin exista: `ls ~/.config/opencode/superpowers/.opencode/plugins/superpowers.js`
2. Verifica el enlace simbólico/unión: `ls -l ~/.config/opencode/plugins/` (macOS/Linux) o `dir /AL %USERPROFILE%\.config\opencode\plugins` (Windows)
3. Revisa los logs de OpenCode: `opencode run "test" --print-logs --log-level DEBUG`
4. Busca el mensaje de carga del plugin en los logs.

### Habilidades no encontradas

1. Verifica el enlace simbólico de habilidades: `ls -l ~/.config/opencode/skills/superpowers` (debe apuntar a superpowers/skills/)
2. Usa la herramienta `skill` de OpenCode para listar las habilidades disponibles.
3. Verifica la estructura de la habilidad: cada una necesita un archivo `SKILL.md` con frontmatter válido.

### Windows: Error "Module not found"

Si ves errores de "Cannot find module" en Windows:
- **Causa:** El comando `ln -sf` de Git Bash copia archivos en lugar de crear enlaces simbólicos.
- **Solución:** Usa uniones de directorios `mklink /J` (ver pasos de instalación en Windows).

### El Bootstrap no aparece

1. Verifica que la habilidad using-superpowers exista: `ls ~/.config/opencode/superpowers/skills/using-superpowers/SKILL.md`
2. Comprueba que la versión de OpenCode soporte el hook `experimental.chat.system.transform`.
3. Reinicia OpenCode tras cambios en el plugin.

## Obtener Ayuda

- Reportar problemas: https://github.com/obra/superpowers/issues
- Documentación principal: https://github.com/obra/superpowers
- Documentación de OpenCode: https://opencode.ai/docs/

## Pruebas

Verifica tu instalación:

```bash
# Verificar que el plugin carga
opencode run --print-logs "hello" 2>&1 | grep -i superpowers

# Verificar que las habilidades son descubribles
opencode run "use skill tool to list all skills" 2>&1 | grep -i superpowers

# Verificar la inyección del bootstrap
opencode run "what superpowers do you have?"
```

El agente debería mencionar que tiene superpowers y poder listar las habilidades de `superpowers/`.