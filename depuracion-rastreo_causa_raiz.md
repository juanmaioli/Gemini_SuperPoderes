# Rastreo de Causa Raíz

## Resumen

Los errores a menudo se manifiestan profundamente en la pila de llamadas (git init en el directorio equivocado, archivo creado en la ubicación incorrecta, base de datos abierta con la ruta errónea). Tu instinto es arreglar donde aparece el error, pero eso es tratar un síntoma.

**Principio fundamental:** Rastrea hacia atrás a través de la cadena de llamadas hasta encontrar el disparador original, luego arregla en la fuente.

## Cuándo Usar

```dot
digraph cuando_usar {
    "¿El error aparece profundo en la pila?" [shape=diamond];
    "¿Se puede rastrear hacia atrás?" [shape=diamond];
    "Arreglar en el punto del síntoma" [shape=box];
    "Rastrear hasta el disparador original" [shape=box];
    "MEJOR: También añadir defensa en profundidad" [shape=box];

    "¿El error aparece profundo en la pila?" -> "¿Se puede rastrear hacia atrás?" [label="sí"];
    "¿Se puede rastrear hacia atrás?" -> "Rastrear hasta el disparador original" [label="sí"];
    "¿Se puede rastrear hacia atrás?" -> "Arreglar en el punto del síntoma" [label="no - callejón sin salida"];
    "Rastrear hasta el disparador original" -> "MEJOR: También añadir defensa en profundidad";
}
```

**Usar cuando:**
- El error ocurre profundo en la ejecución (no en el punto de entrada).
- La traza de la pila (stack trace) muestra una cadena de llamadas larga.
- No está claro dónde se originaron los datos inválidos.
- Necesitás encontrar qué prueba o código dispara el problema.

## El Proceso de Rastreo

### 1. Observar el Síntoma
```
Error: git init failed in /Users/jesse/project/packages/core
```

### 2. Encontrar la Causa Inmediata
**¿Qué código causa esto directamente?**
```typescript
await execFileAsync('git', ['init'], { cwd: projectDir });
```

### 3. Preguntar: ¿Qué llamó a esto?
```typescript
WorktreeManager.createSessionWorktree(projectDir, sessionId)
  → llamado por Session.initializeWorkspace()
  → llamado por Session.create()
  → llamado por la prueba en Project.create()
```

### 4. Seguir Rastreando hacia Arriba
**¿Qué valor se pasó?**
- `projectDir = ''` (¡cadena vacía!)
- Una cadena vacía como `cwd` se resuelve como `process.cwd()`.
- ¡Ese es el directorio del código fuente!

### 5. Encontrar el Disparador Original
**¿De dónde vino la cadena vacía?**
```typescript
const context = setupCoreTest(); // Retorna { tempDir: '' }
Project.create('name', context.tempDir); // ¡Accedido antes de beforeEach!
```

## Añadir Trazas de la Pila (Stack Traces)

Cuando no podés rastrear manualmente, añadí instrumentación:

```typescript
// Antes de la operación problemática
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    stack,
  });

  await execFileAsync('git', ['init'], { cwd: directory });
}
```

**Crítico:** Usá `console.error()` en las pruebas (no el logger, ya que podría no mostrarse).

**Ejecutar y capturar:**
```bash
npm test 2>&1 | grep 'DEBUG git init'
```

**Analizar las trazas de la pila:**
- Buscá nombres de archivos de prueba.
- Encontrá el número de línea que dispara la llamada.
- Identificá el patrón (¿misma prueba? ¿mismo parámetro?).

## Encontrar qué prueba causa contaminación

Si algo aparece durante las pruebas pero no sabés qué prueba lo causa:

Usá el script de bisección `find-polluter.sh` en este directorio:

```bash
./find-polluter.sh '.git' 'src/**/*.test.ts'
```

Ejecuta las pruebas una por una y se detiene en el primer contaminador. Consultá el script para su uso.

## Ejemplo Real: projectDir vacío

**Síntoma:** `.git` creado en `packages/core/` (código fuente).

**Cadena de rastreo:**
1. `git init` se ejecuta en `process.cwd()` ← parámetro cwd vacío.
2. WorktreeManager llamado con projectDir vacío.
3. Session.create() recibió una cadena vacía.
4. La prueba accedió a `context.tempDir` antes del beforeEach.
5. setupCoreTest() retorna `{ tempDir: '' }` inicialmente.

**Causa raíz:** Inicialización de variable de nivel superior accediendo a un valor vacío.

**Solución:** Se convirtió `tempDir` en un getter que lanza un error si se accede antes del beforeEach.

**También se añadió defensa en profundidad:**
- Capa 1: Project.create() valida el directorio.
- Capa 2: WorkspaceManager valida que no esté vacío.
- Capa 3: Guardia de NODE_ENV rechaza git init fuera de tmpdir.
- Capa 4: Registro de traza de la pila antes de git init.

## Principio Clave

```dot
digraph principle {
    "Causa inmediata encontrada" [shape=ellipse];
    "¿Se puede rastrear un nivel más arriba?" [shape=diamond];
    "Rastrear hacia atrás" [shape=box];
    "¿Es esta la fuente?" [shape=diamond];
    "Arreglar en la fuente" [shape=box];
    "Añadir validación en cada capa" [shape=box];
    "Error imposible" [shape=doublecircle];
    "NUNCA arregles solo el síntoma" [shape=octagon, style=filled, fillcolor=red, fontcolor=white];

    "Causa inmediata encontrada" -> "¿Se puede rastrear un nivel más arriba?";
    "¿Se puede rastrear un nivel más arriba?" -> "Rastrear hacia atrás" [label="sí"];
    "¿Se puede rastrear un nivel más arriba?" -> "NUNCA arregles solo el síntoma" [label="no"];
    "Rastrear hacia atrás" -> "¿Es esta la fuente?";
    "¿Es esta la fuente?" -> "Rastrear hacia atrás" [label="no - sigue adelante"];
    "¿Es esta la fuente?" -> "Arreglar en la fuente" [label="sí"];
    "Arreglar en la fuente" -> "Añadir validación en cada capa";
    "Añadir validación en cada capa" -> "Error imposible";
}
```

**NUNCA arregles solo donde aparece el error.** Rastrea hacia atrás para encontrar el disparador original.

## Consejos para las Trazas de la Pila

**En pruebas:** Usá `console.error()`, no el logger (el logger puede estar suprimido).
**Antes de la operación:** Registrá antes de la operación peligrosa, no después de que falle.
**Incluir contexto:** Directorio, cwd, variables de entorno, marcas de tiempo.
**Capturar pila:** `new Error().stack` muestra la cadena de llamadas completa.

## Impacto en el Mundo Real

De una sesión de depuración (03-10-2025):
- Se encontró la causa raíz a través de un rastreo de 5 niveles.
- Se arregló en la fuente (validación del getter).
- Se añadieron 4 capas de defensa.
- 1847 pruebas pasadas, cero contaminación.