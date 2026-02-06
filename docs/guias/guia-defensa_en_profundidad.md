# Validación de Defensa en Profundidad

## Resumen

Cuando corregís un error causado por datos inválidos, añadir una validación en un solo lugar parece suficiente. Pero esa única comprobación puede ser eludida por diferentes rutas de código, refactorizaciones o mocks.

**Principio fundamental:** Validá en CADA capa por la que pasen los datos. Hacé que el error sea estructuralmente imposible.

## Por qué usar múltiples capas

Validación única: "Corregimos el error".
Múltiples capas: "Hicimos que el error sea imposible".

Diferentes capas capturan diferentes casos:
- La validación de entrada captura la mayoría de los errores.
- La lógica de negocio captura los casos de borde.
- Las guardias de entorno previenen peligros específicos del contexto.
- El registro de depuración (debug logging) ayuda cuando otras capas fallan.

## Las Cuatro Capas

### Capa 1: Validación del Punto de Entrada
**Propósito:** Rechazar entradas obviamente inválidas en el límite de la API.

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory || workingDirectory.trim() === '') {
    throw new Error('workingDirectory no puede estar vacío');
  }
  if (!existsSync(workingDirectory)) {
    throw new Error(`workingDirectory no existe: ${workingDirectory}`);
  }
  if (!statSync(workingDirectory).isDirectory()) {
    throw new Error(`workingDirectory no es un directorio: ${workingDirectory}`);
  }
  // ... proceder
}
```

### Capa 2: Validación de la Lógica de Negocio
**Propósito:** Asegurar que los datos tengan sentido para esta operación.

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) {
    throw new Error('projectDir es requerido para la inicialización del espacio de trabajo');
  }
  // ... proceder
}
```

### Capa 3: Guardias de Entorno
**Propósito:** Prevenir operaciones peligrosas en contextos específicos.

```typescript
async function gitInit(directory: string) {
  // En las pruebas, rechazar git init fuera de los directorios temporales
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));

    if (!normalized.startsWith(tmpDir)) {
      throw new Error(
        `Rechazando git init fuera del directorio temporal durante las pruebas: ${directory}`
      );
    }
  }
  // ... proceder
}
```

### Capa 4: Instrumentación de Depuración
**Propósito:** Capturar el contexto para el análisis forense.

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  logger.debug('A punto de ejecutar git init', {
    directory,
    cwd: process.cwd(),
    stack,
  });
  // ... proceder
}
```

## Aplicación del Patrón

Cuando encuentres un error:

1. **Rastreá el flujo de datos:** ¿Dónde se origina el valor incorrecto? ¿Dónde se usa?
2. **Mapeá todos los puntos de control:** Enumerá cada punto por el que pasan los datos.
3. **Añadí validación en cada capa:** Entrada, negocio, entorno, depuración.
4. **Probá cada capa:** Intentá eludir la capa 1 y verificá que la capa 2 lo capture.

## Ejemplo de la Sesión

Error: Un `projectDir` vacío causó un `git init` en el código fuente.

**Flujo de datos:**
1. Configuración de la prueba → cadena vacía.
2. `Project.create(name, '')`
3. `WorkspaceManager.createWorkspace('')`
4. `git init` se ejecuta en `process.cwd()`.

**Cuatro capas añadidas:**
- Capa 1: `Project.create()` valida que no esté vacío/exista/sea escribible.
- Capa 2: `WorkspaceManager` valida que `projectDir` no esté vacío.
- Capa 3: `WorktreeManager` rechaza `git init` fuera de tmpdir en las pruebas.
- Capa 4: Registro de la traza de la pila antes de `git init`.

**Resultado:** Las 1847 pruebas pasaron, error imposible de reproducir.

## Perspectiva Clave

Las cuatro capas eran necesarias. Durante las pruebas, cada capa capturó errores que las otras pasaron por alto:
- Diferentes rutas de código eludieron la validación de entrada.
- Los mocks eludieron las comprobaciones de la lógica de negocio.
- Los casos de borde en diferentes plataformas necesitaron guardias de entorno.
- El registro de depuración identificó el mal uso estructural.

**No te detengas en un solo punto de validación.** Añadí comprobaciones en cada capa.