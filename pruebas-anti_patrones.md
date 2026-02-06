# Anti-patrones de Prueba

**Cargá esta referencia cuando:** estés escribiendo o cambiando pruebas, añadiendo mocks, o tengas la tentación de añadir métodos exclusivos para pruebas en el código de producción.

## Resumen

Las pruebas deben verificar el comportamiento real, no el comportamiento de los mocks. Los mocks son un medio para aislar, no el objeto de la prueba.

**Principio fundamental:** Probá lo que hace el código, no lo que hacen los mocks.

**Seguir un TDD estricto previene estos anti-patrones.**

## Las Leyes de Hierro

```
1. NUNCA pruebes el comportamiento de un mock.
2. NUNCA añadas métodos exclusivos para pruebas a las clases de producción.
3. NUNCA uses mocks sin entender las dependencias.
```

## Anti-patrón 1: Probar el Comportamiento del Mock

**La violación:**
```typescript
// ❌ MAL: Probando que el mock existe
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByTestId('sidebar-mock')).toBeInTheDocument();
});
```

**Por qué está mal:**
- Estás verificando que el mock funciona, no que el componente funciona.
- La prueba pasa cuando el mock está presente y falla cuando no lo está.
- No te dice nada sobre el comportamiento real.

**La corrección de tu socio humano:** "¿Estamos probando el comportamiento de un mock?"

**La solución:**
```typescript
// ✅ BIEN: Probar el componente real o no usar un mock
test('renders sidebar', () => {
  render(<Page />);  // No simular el sidebar
  expect(screen.getByRole('navigation')).toBeInTheDocument();
});

// O, si el sidebar debe simularse por aislamiento:
// No hagas aserciones sobre el mock; probá el comportamiento de Page con el sidebar presente.
```

### Función de Guardia (Gate Function)

```
ANTES de hacer una aserción sobre cualquier elemento de un mock:
  Preguntá: "¿Estoy probando el comportamiento real del componente o solo la existencia del mock?"

  SI estás probando la existencia del mock:
    DETENETE: Eliminá la aserción o dejá de simular el componente.

  Probá el comportamiento real en su lugar.
```

## Anti-patrón 2: Métodos Exclusivos para Pruebas en Producción

**La violación:**
```typescript
// ❌ MAL: destroy() solo se usa en las pruebas
class Session {
  async destroy() {  // ¡Parece un API de producción!
    await this._workspaceManager?.destroyWorkspace(this.id);
    // ... limpieza
  }
}

// En las pruebas
afterEach(() => session.destroy());
```

**Por qué está mal:**
- Clase de producción contaminada con código exclusivo para pruebas.
- Peligroso si se llama accidentalmente en producción.
- Viola YAGNI y la separación de incumbencias.
- Confunde el ciclo de vida del objeto con el ciclo de vida de la entidad.

**La solución:**
```typescript
// ✅ BIEN: Las utilidades de prueba manejan la limpieza de las pruebas
// Session no tiene destroy(); es stateless en producción.

// En test-utils/
export async function cleanupSession(session: Session) {
  const workspace = session.getWorkspaceInfo();
  if (workspace) {
    await workspaceManager.destroyWorkspace(workspace.id);
  }
}

// En las pruebas
afterEach(() => cleanupSession(session));
```

### Función de Guardia (Gate Function)

```
ANTES de añadir cualquier método a una clase de producción:
  Preguntá: "¿Esto solo lo usan las pruebas?"

  SI la respuesta es sí:
    DETENETE: No lo añadas.
    Ponelo en las utilidades de prueba en su lugar.

  Preguntá: "¿Esta clase es dueña del ciclo de vida de este recurso?"

  SI la respuesta es no:
    DETENETE: Esta no es la clase correcta para este método.
```

## Anti-patrón 3: Simular (Mocking) sin Entender

**La violación:**
```typescript
// ❌ MAL: El mock rompe la lógica de la prueba
test('detects duplicate server', () => {
  // ¡El mock previene la escritura de la configuración de la que depende la prueba!
  vi.mock('ToolCatalog', () => ({
    discoverAndCacheTools: vi.fn().mockResolvedValue(undefined)
  }));

  await addServer(config);
  await addServer(config);  // Debería lanzar un error, ¡pero no lo hará!
});
```

**Por qué está mal:**
- El método simulado tenía un efecto secundario del que dependía la prueba (escribir la configuración).
- Simular en exceso para "estar seguro" rompe el comportamiento real.
- La prueba pasa por la razón equivocada o falla misteriosamente.

**La solución:**
```typescript
// ✅ BIEN: Simular al nivel correcto
test('detects duplicate server', () => {
  // Simulá la parte lenta, preservá el comportamiento que la prueba necesita
  vi.mock('MCPServerManager'); // Solo simulá el inicio lento del servidor

  await addServer(config);  // Configuración escrita
  await addServer(config);  // Duplicado detectado ✓
});
```

### Función de Guardia (Gate Function)

```
ANTES de simular cualquier método:
  DETENETE: No lo simules todavía.

  1. Preguntá: "¿Qué efectos secundarios tiene el método real?"
  2. Preguntá: "¿Depende esta prueba de alguno de esos efectos secundarios?"
  3. Preguntá: "¿Entiendo completamente lo que necesita esta prueba?"

  SI depende de efectos secundarios:
    Simulá a un nivel inferior (la operación real lenta/externa).
    O usá dobles de prueba que preserven el comportamiento necesario.
    NO el método de alto nivel del que depende la prueba.

  SI no estás seguro de qué depende la prueba:
    Ejecutá la prueba con la implementación real PRIMERO.
    Observá qué es lo que realmente necesita suceder.
    LUEGO añadí una simulación mínima al nivel adecuado.

  Señales de alerta:
    - "Lo voy a simular para estar seguro".
    - "Esto podría ser lento, mejor lo simulo".
    - Simular sin entender la cadena de dependencias.
```

## Anti-patrón 4: Mocks Incompletos

**La violación:**
```typescript
// ❌ MAL: Mock parcial, solo los campos que creés que necesitás
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' }
  // Faltan: metadatos que el código de más adelante usa
};

// Más tarde: falla cuando el código accede a response.metadata.requestId
```

**Por qué está mal:**
- **Los mocks parciales ocultan suposiciones estructurales:** solo incluiste los campos que conocés.
- **El código posterior puede depender de campos que no incluiste:** fallas silenciosas.
- **Las pruebas pasan pero la integración falla:** el mock es incompleto, el API real es completo.
- **Falsa confianza:** la prueba no demuestra nada sobre el comportamiento real.

**La Ley de Hierro:** Simulá la estructura de datos COMPLETA tal como existe en la realidad, no solo los campos que usa tu prueba inmediata.

**La solución:**
```typescript
// ✅ BIEN: Reflejar la integridad del API real
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  metadata: { requestId: 'req-789', timestamp: 1234567890 }
  // Todos los campos que retorna el API real
};
```

### Función de Guardia (Gate Function)

```
ANTES de crear respuestas simuladas (mocks):
  Comprobá: "¿Qué campos contiene la respuesta real del API?"

  Acciones:
    1. Examiná la respuesta real del API a partir de la documentación o ejemplos.
    2. Incluí TODOS los campos que el sistema podría consumir más adelante.
    3. Verificá que el mock coincida completamente con el esquema de la respuesta real.

  Crítico:
    Si estás creando un mock, debés entender la estructura COMPLETA.
    Los mocks parciales fallan silenciosamente cuando el código depende de campos omitidos.

  Si tenés dudas: Incluí todos los campos documentados.
```

## Anti-patrón 5: Las Pruebas de Integración como Pensamiento de Último Momento

**La violación:**
```
✅ Implementación terminada
❌ No se escribieron pruebas
"Listo para probar"
```

**Por qué está mal:**
- Probar es parte de la implementación, no un seguimiento opcional.
- El TDD habría evitado esto.
- No se puede decir que está terminado sin las pruebas.

**La solución:**
```
Ciclo TDD:
1. Escribir la prueba que falla.
2. Implementar para que pase.
3. Refaccionar.
4. RECIÉN AHÍ decir que está terminado.
```

## Cuando los Mocks se vuelven demasiado complejos

**Señales de advertencia:**
- La configuración del mock es más larga que la lógica de la prueba.
- Simular todo para que la prueba pase.
- Mocks a los que les faltan métodos que los componentes reales sí tienen.
- La prueba se rompe cuando el mock cambia.

**La pregunta de tu socio humano:** "¿Necesitamos estar usando un mock acá?"

**Considerá:** Las pruebas de integración con componentes reales suelen ser más sencillas que los mocks complejos.

## El TDD previene estos anti-patrones

**Por qué ayuda el TDD:**
1. **Escribir la prueba primero:** te obliga a pensar en qué estás probando realmente.
2. **Verla fallar:** confirma que la prueba evalúa el comportamiento real, no los mocks.
3. **Implementación mínima:** evita que se infiltren métodos exclusivos para pruebas.
4. **Dependencias reales:** ves lo que la prueba realmente necesita antes de simular.

**Si estás probando el comportamiento de un mock, violaste el TDD:** añadiste mocks sin ver fallar la prueba contra el código real primero.

## Referencia Rápida

| Anti-patrón | Solución |
|--------------|-----|
| Aserción sobre elementos del mock | Probar el componente real o dejar de simularlo. |
| Métodos exclusivos para pruebas en producción | Mover a las utilidades de prueba. |
| Simular sin entender | Entender primero las dependencias, simular mínimamente. |
| Mocks incompletos | Reflejar el API real por completo. |
| Pruebas como pensamiento posterior | TDD: las pruebas primero. |
| Mocks ultra complejos | Considerar pruebas de integración. |

## Señales de Alerta (Red Flags)

- Aserciones que buscan IDs de prueba `*-mock`.
- Métodos que solo se llaman en los archivos de prueba.
- La configuración del mock representa más del 50% de la prueba.
- La prueba falla cuando eliminás el mock.
- No podés explicar por qué es necesario el mock.
- Simular "solo para estar seguro".

## Conclusión

**Los mocks son herramientas para aislar, no objetos para probar.**

Si el TDD revela que estás probando el comportamiento de un mock, vas por mal camino.

Solución: Probá el comportamiento real o cuestioná por qué estás simulando algo en primer lugar.