# Superpowers para Codex

Guía para usar Superpowers con OpenAI Codex mediante el descubrimiento nativo de habilidades (skills).

## Instalación Rápida

Dile a Codex:

```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.codex/INSTALL.md
```

## Instalación Manual

### Requisitos Previos

- CLI de OpenAI Codex
- Git

### Pasos

1. Clona el repositorio:
   ```bash
   git clone https://github.com/obra/superpowers.git ~/.codex/superpowers
   ```

2. Crea el enlace simbólico de habilidades:
   ```bash
   mkdir -p ~/.agents/skills
   ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers
   ```

3. Reinicia Codex.

### Windows

Usa una unión (junction) en lugar de un enlace simbólico (funciona sin el Modo de Desarrollador):

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\superpowers" "$env:USERPROFILE\.codex\superpowers\skills"
```

## Cómo Funciona

Codex tiene un sistema nativo de descubrimiento de habilidades: escanea `~/.agents/skills/` al inicio, analiza el frontmatter de `SKILL.md` y carga las habilidades a pedido. Las habilidades de Superpowers se hacen visibles mediante un único enlace simbólico:

```
~/.agents/skills/superpowers/ → ~/.codex/superpowers/skills/
```

La habilidad `using-superpowers` se descubre automáticamente y refuerza la disciplina en el uso de habilidades; no se requiere configuración adicional.

## Uso

Las habilidades se descubren automáticamente. Codex las activa cuando:
- Mencionas una habilidad por su nombre (ej. "usar brainstorming")
- La tarea coincide con la descripción de una habilidad
- La habilidad `using-superpowers` dirige a Codex a usar una

### Habilidades Personales

Crea tus propias habilidades en `~/.agents/skills/`:

```bash
mkdir -p ~/.agents/skills/mi-habilidad
```

Crea `~/.agents/skills/mi-habilidad/SKILL.md`:

```markdown
---
name: mi-habilidad
description: Usar cuando [condición] - [qué hace]
---

# Mi Habilidad

[Contenido de tu habilidad aquí]
```

El campo `description` es cómo Codex decide cuándo activar una habilidad automáticamente; escríbelo como una condición de activación clara.

## Actualización

```bash
cd ~/.codex/superpowers && git pull
```

Las habilidades se actualizan instantáneamente a través del enlace simbólico.

## Desinstalación

```bash
rm ~/.agents/skills/superpowers
```

**Windows (PowerShell):**
```powershell
Remove-Item "$env:USERPROFILE\.agents\skills\superpowers"
```

Opcionalmente, elimina el clon: `rm -rf ~/.codex/superpowers` (Windows: `Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\superpowers"`).

## Solución de Problemas

### Las habilidades no aparecen

1. Verifica el enlace simbólico: `ls -la ~/.agents/skills/superpowers`
2. Comprueba que las habilidades existen: `ls ~/.codex/superpowers/skills`
3. Reinicia Codex: las habilidades se descubren al inicio.

### Problemas con uniones en Windows

Las uniones normalmente funcionan sin permisos especiales. Si la creación falla, intenta ejecutar PowerShell como administrador.

## Obtener Ayuda

- Reportar problemas: https://github.com/obra/superpowers/issues
- Documentación principal: https://github.com/obra/superpowers