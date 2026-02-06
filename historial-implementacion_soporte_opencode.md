# Plan de Implementación del Soporte para OpenCode

> **Para Claude:** SUB-HABILIDAD REQUERIDA: Usá `superpowers:executing-plans` para implementar este plan tarea por tarea.

**Objetivo:** Añadir soporte completo de superpowers para OpenCode.ai con un plugin nativo en JavaScript que comparta la funcionalidad principal con la implementación de Codex existente.

**Arquitectura:** Extraer la lógica común de descubrimiento/análisis de habilidades a `lib/skills-core.js`, refaccionar Codex para usarla y luego construir el plugin de OpenCode usando su API nativa con herramientas personalizadas y ganchos de sesión.

**Stack Tecnológico:** Node.js, JavaScript, API de Plugins de OpenCode, Git worktrees.

---

## Fase 1: Crear el Módulo Central Compartido

### Tarea 1: Extraer el Análisis de Frontmatter

**Archivos:**
- Crear: `lib/skills-core.js`
- Referencia: `.codex/superpowers-codex` (líneas 40-74)

**Paso 1: Crear lib/skills-core.js con la función extractFrontmatter**

```javascript
#!/usr/bin/env node

const fs = require('fs');
const path = require('path');

/**
 * Extrae el frontmatter YAML de un archivo de habilidad.
 */
function extractFrontmatter(filePath) {
    try {
        const content = fs.readFileSync(filePath, 'utf8');
        const lines = content.split('\n');

        let inFrontmatter = false;
        let name = '';
        let description = '';

        for (const line of lines) {
            if (line.trim() === '---') {
                if (inFrontmatter) break;
                inFrontmatter = true;
                continue;
            }

            if (inFrontmatter) {
                const match = line.match(/^(\w+):\s*(.*)$/);
                if (match) {
                    const [, key, value] = match;
                    switch (key) {
                        case 'name':
                            name = value.trim();
                            break;
                        case 'description':
                            description = value.trim();
                            break;
                    }
                }
            }
        }

        return { name, description };
    } catch (error) {
        return { name: '', description: '' };
    }
}

module.exports = {
    extractFrontmatter
};
```

**Paso 2: Verificar que el archivo fue creado**
Ejecutar: `ls -l lib/skills-core.js`

**Paso 3: Commit**
```bash
git add lib/skills-core.js
git commit -m "feat: crear módulo central de habilidades compartido con analizador de frontmatter"
```

---

### Tarea 2: Extraer la Lógica de Descubrimiento de Habilidades

**Paso 1: Añadir la función findSkillsInDir a skills-core.js**

```javascript
/**
 * Encuentra todos los archivos SKILL.md en un directorio de forma recursiva.
 */
function findSkillsInDir(dir, sourceType, maxDepth = 3) {
    const skills = [];
    if (!fs.existsSync(dir)) return skills;

    function recurse(currentDir, depth) {
        if (depth > maxDepth) return;
        const entries = fs.readdirSync(currentDir, { withFileTypes: true });

        for (const entry of entries) {
            const fullPath = path.join(currentDir, entry.name);
            if (entry.isDirectory()) {
                const skillFile = path.join(fullPath, 'SKILL.md');
                if (fs.existsSync(skillFile)) {
                    const { name, description } = extractFrontmatter(skillFile);
                    skills.push({
                        path: fullPath,
                        skillFile: skillFile,
                        name: name || entry.name,
                        description: description || '',
                        sourceType: sourceType
                    });
                }
                recurse(fullPath, depth + 1);
            }
        }
    }

    recurse(dir, 0);
    return skills;
}
```

---

[... El resto del plan sigue la misma estructura de traducción técnica ...]