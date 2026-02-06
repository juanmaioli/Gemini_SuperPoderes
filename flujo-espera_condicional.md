# Espera Basada en Condiciones

## Resumen

Las pruebas inestables (flaky) a menudo intentan adivinar el tiempo con retrasos arbitrarios. Esto crea condiciones de carrera donde las pruebas pasan en máquinas rápidas pero fallan bajo carga o en CI.

**Principio fundamental:** Esperá por la condición real que te importa, no adivines cuánto tiempo toma.

## Cuándo Usar

```dot
digraph cuando_usar {
    "¿La prueba usa setTimeout/sleep?" [shape=diamond];
    "¿Probando comportamiento de temporización?" [shape=diamond];
    "Documentar POR QUÉ se necesita el tiempo de espera" [shape=box];
    "Usar espera basada en condiciones" [shape=box];

    "¿La prueba usa setTimeout/sleep?" -> "¿Probando comportamiento de temporización?" [label="sí"];
    "¿Probando comportamiento de temporización?" -> "Documentar POR QUÉ se necesita el tiempo de espera" [label="sí"];
    "¿Probando comportamiento de temporización?" -> "Usar espera basada en condiciones" [label="no"];
}
```

**Usar cuando:**
- Las pruebas tienen retrasos arbitrarios (`setTimeout`, `sleep`, `time.sleep()`).
- Las pruebas son inestables (pasan a veces, fallan bajo carga).
- Las pruebas fallan por tiempo de espera al ejecutarse en paralelo.
- Estás esperando a que se completen operaciones asíncronas.

**No usar cuando:**
- Probás el comportamiento real de temporización (intervalos de debounce o throttle).
- Siempre documentá el POR QUÉ si usás un tiempo de espera arbitrario.

## Patrón Principal

```typescript
// ❌ ANTES: Adivinando el tiempo
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ DESPUÉS: Esperando por la condición
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## Patrones Rápidos

| Escenario | Patrón |
|----------|---------|
| Esperar por evento | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| Esperar por estado | `waitFor(() => machine.state === 'ready')` |
| Esperar por conteo | `waitFor(() => items.length >= 5)` |
| Esperar por archivo | `waitFor(() => fs.existsSync(path))` |
| Condición compleja | `waitFor(() => obj.ready && obj.value > 10)` |

## Implementación

Función de sondeo (polling) genérica:
```typescript
async function waitFor<T>(
  condition: () => T | undefined | null | false,
  description: string,
  timeoutMs = 5000
): Promise<T> {
  const startTime = Date.now();

  while (true) {
    const result = condition();
    if (result) return result;

    if (Date.now() - startTime > timeoutMs) {
      throw new Error(`Tiempo de espera agotado esperando por ${description} después de ${timeoutMs}ms`);
    }

    await new Promise(r => setTimeout(r, 10)); // Sondea cada 10ms
  }
}
```

Consultá `condition-based-waiting-example.ts` en este directorio para una implementación completa con ayudantes específicos de dominio (`waitForEvent`, `waitForEventCount`, `waitForEventMatch`) de una sesión de depuración real.

## Errores Comunes

**❌ Sondear demasiado rápido:** `setTimeout(check, 1)` - desperdicia CPU.
**✅ Solución:** Sondear cada 10ms.

**❌ Sin tiempo de espera:** Bucle infinito si la condición nunca se cumple.
**✅ Solución:** Siempre incluir un tiempo de espera con un error claro.

**❌ Datos obsoletos:** Cachear el estado antes del bucle.
**✅ Solución:** Llamar al getter dentro del bucle para obtener datos frescos.

## Cuándo un tiempo de espera arbitrario ES correcto

```typescript
// La herramienta marca cada 100ms - necesitamos 2 marcas para verificar la salida parcial
await waitForEvent(manager, 'TOOL_STARTED'); // Primero: esperar por la condición
await new Promise(r => setTimeout(r, 200));   // Luego: esperar por el comportamiento temporizado
// 200ms = 2 marcas a intervalos de 100ms - documentado y justificado
```

**Requisitos:**
1. Primero esperar por la condición disparadora.
2. Basado en una temporización conocida (sin adivinar).
3. Comentario explicando el POR QUÉ.

## Impacto en el Mundo Real

De una sesión de depuración (03-10-2025):
- Se arreglaron 15 pruebas inestables en 3 archivos.
- Tasa de aprobación: 60% → 100%.
- Tiempo de ejecución: 40% más rápido.
- No más condiciones de carrera.