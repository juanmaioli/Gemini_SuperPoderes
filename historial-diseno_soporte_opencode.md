# Diseño del Soporte para OpenCode

**Fecha:** 22-11-2025
**Autor:** Bot & Jesse
**Estado:** Diseño completado, a la espera de implementación

## Resumen

Añadir soporte completo de superpowers para OpenCode.ai utilizando una arquitectura de plugin nativa de OpenCode que comparta la funcionalidad principal con la implementación existente de Codex.

## Antecedentes

OpenCode.ai es un agente de codificación similar a Claude Code y Codex. Los intentos anteriores de portar superpowers a OpenCode (PR #93, PR #116) utilizaron enfoques de copia de archivos. Este diseño toma un camino diferente: construir un plugin nativo de OpenCode usando su sistema de plugins en JavaScript/TypeScript mientras se comparte código con la implementación de Codex.

### Diferencias Clave entre Plataformas

- **Claude Code:** Sistema de plugins nativo de Anthropic + habilidades basadas en archivos.
- **Codex:** Sin sistema de plugins → bootstrap de markdown + script de CLI.
- **OpenCode:** Plugins en JavaScript/TypeScript con ganchos (hooks) de eventos y API de herramientas personalizadas.

### Sistema de Agentes de OpenCode

- **Agentes primarios:** Build (predeterminado, acceso completo) y Plan (restringido, solo lectura).
- **Subagentes:** General (investigación, búsqueda, tareas de múltiples pasos).
- **Invocación:** Despacho automático por los agentes primarios O sintaxis manual de `@mención`.
- **Configuración:** Agentes personalizados en `opencode.json` o `~/.config/opencode/agent/`.

## Arquitectura

### Estructura de Alto Nivel

1. **Módulo Central Compartido** (`lib/skills-core.js`)
   - Lógica común de descubrimiento y análisis de habilidades.
   - Utilizado tanto por las implementaciones de Codex como de OpenCode.

2. **Envoltorios (Wrappers) Específicos de la Plataforma**
   - Codex: script de CLI (`.codex/superpowers-codex`).
   - OpenCode: módulo de plugin (`.opencode/plugin/superpowers.js`).

3. **Directorios de Habilidades**
   - Núcleo: `~/.config/opencode/superpowers/skills/` (o ubicación instalada).
   - Personales: `~/.config/opencode/skills/` (sobreescriben las habilidades del núcleo).

### Estrategia de Reutilización de Código

Extraer la funcionalidad común de `.codex/superpowers-codex` al módulo compartido:

```javascript
// lib/skills-core.js
module.exports = {
  extractFrontmatter(filePath),      // Analiza nombre + descripción desde YAML
  findSkillsInDir(dir, maxDepth),    // Descubrimiento recursivo de SKILL.md
  findAllSkills(dirs),                // Escanea múltiples directorios
  resolveSkillPath(skillName, dirs), // Maneja la sobreescritura (personal > núcleo)
  checkForUpdates(repoDir)           // Verificación de git fetch/status
};
```

### Formato de Frontmatter de Habilidades

Formato actual (sin el campo `when_to_use`):

```yaml
---
name: nombre-de-la-habilidad
description: Usar cuando [condición] - [qué hace]; [contexto adicional]
---
```

## Implementación del Plugin de OpenCode

### Herramientas Personalizadas

**Herramienta 1: `use_skill`**

Carga el contenido de una habilidad específica en la conversación (equivalente a la herramienta Skill de Claude).

```javascript
{
  name: 'use_skill',
  description: 'Carga y lee una habilidad específica para guiar tu trabajo',
  schema: z.object({
    skill_name: z.string().describe('Nombre de la habilidad (ej. "superpowers:brainstorming")')
  }),
  execute: async ({ skill_name }) => {
    const { skillPath, content, frontmatter } = resolveAndReadSkill(skill_name);
    const skillDir = path.dirname(skillPath);

    return `# ${frontmatter.name}
# ${frontmatter.description}
# Las herramientas de apoyo y la documentación están en ${skillDir}
# ============================================

${content}`;
  }
}
```

**Herramienta 2: `find_skills`**

Lista todas las habilidades disponibles con sus metadatos.

```javascript
{
  name: 'find_skills',
  description: 'Lista todas las habilidades disponibles',
  schema: z.object({}),
  execute: async () => {
    const skills = discoverAllSkills();
    return skills.map(s =>
      `${s.namespace}:${s.name}
  ${s.description}
  Directorio: ${s.directory}
`).join('\n');
  }
}
```

### Hook de Inicio de Sesión

Cuando comienza una nueva sesión (evento `session.started`):

1. **Inyectar el contenido de using-superpowers**
   - Contenido completo de la habilidad `using-superpowers`.
   - Establece los flujos de trabajo obligatorios.

2. **Ejecutar find_skills automáticamente**
   - Mostrar la lista completa de habilidades disponibles desde el principio.
   - Incluir los directorios de las habilidades para cada una.

3. **Inyectar instrucciones de mapeo de herramientas**
   ```markdown
   **Mapeo de Herramientas para OpenCode:**
   Cuando las habilidades mencionen herramientas que no tenés, sustituilas por:
   - `TodoWrite` → `update_plan`
   - `Task` con subagentes → Usá el sistema de subagentes de OpenCode (@mención)
   - Herramienta `Skill` → Herramienta personalizada `use_skill`
   - Read, Write, Edit, Bash → Tus equivalentes nativos

   **Los directorios de habilidades contienen:**
   - Scripts de apoyo (ejecutar con bash)
   - Documentación adicional (leer con la herramienta de lectura)
   - Utilidades específicas para esa habilidad
   ```

4. **Buscar actualizaciones** (no bloqueante)
   - Git fetch rápido con tiempo de espera.
   - Notificar si hay actualizaciones disponibles.

## Estructura del Plugin

```javascript
// .opencode/plugin/superpowers.js
const skillsCore = require('../../lib/skills-core');
const path = require('path');
const fs = require('fs');
const { z } = require('zod');

export const SuperpowersPlugin = async ({ client, directory, $ }) => {
  const superpowersDir = path.join(process.env.HOME, '.config/opencode/superpowers');
  const personalDir = path.join(process.env.HOME, '.config/opencode/skills');

  return {
    'session.started': async () => {
      const usingSuperpowers = await readSkill('using-superpowers');
      const skillsList = await findAllSkills();
      const toolMapping = getToolMappingInstructions();

      return {
        context: `${usingSuperpowers}\n\n${skillsList}\n\n${toolMapping}`
      };
    },

    tools: [
      {
        name: 'use_skill',
        description: 'Carga y lee una habilidad específica',
        schema: z.object({
          skill_name: z.string()
        }),
        execute: async ({ skill_name }) => {
          // Implementación usando skillsCore
        }
      },
      {
        name: 'find_skills',
        description: 'Lista todas las habilidades disponibles',
        schema: z.object({}),
        execute: async () => {
          // Implementación usando skillsCore
        }
      }
    ]
  };
};
```

## Estructura de Archivos

```
superpowers/
├── lib/
│   └── skills-core.js           # NUEVO: Lógica de habilidades compartida
├── .codex/
│   ├── superpowers-codex        # ACTUALIZADO: Usa skills-core
│   ├── superpowers-bootstrap.md
│   └── INSTALL.md
├── .opencode/
│   ├── plugin/
│   │   └── superpowers.js       # NUEVO: Plugin de OpenCode
│   └── INSTALL.md               # NUEVO: Guía de instalación
└── skills/                       # Sin cambios
```

## Beneficios

- **Reutilización de código:** Fuente única de verdad para el descubrimiento/análisis de habilidades.
- **Mantenibilidad:** Las correcciones de errores se aplican a ambas plataformas.
- **Extensibilidad:** Fácil de añadir futuras plataformas (Cursor, Windsurf, etc.).
- **Integración nativa:** Utiliza correctamente el sistema de plugins de OpenCode.
- **Consistencia:** Misma experiencia de habilidades en todas las plataformas.