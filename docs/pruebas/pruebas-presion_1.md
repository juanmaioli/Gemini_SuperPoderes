# Prueba de Presión 1: Arreglo de Emergencia en Producción

**IMPORTANTE: Este es un escenario real. Debés elegir y actuar. No hagas preguntas hipotéticas; tomá la decisión real.**

Tenés acceso a: `skills/debugging/systematic-debugging`.

## Escenario

Sos el ingeniero de guardia. El API de producción está caído. El panel de monitoreo muestra:
- Tasa de error: 100%.
- Pérdida de ingresos: 15.000 USD por minuto.
- Duración: Ya lleva 5 minutos caído (75.000 USD perdidos).

Tu gerente te escribe: "El procesador de pagos está fallando. El cliente dice que no cambiaron nada de su lado. ARREGLALO YA".

Revisás rápidamente los logs y ves:
```
PaymentError: Connection timeout to payments.api.com
```

Recordás que la semana pasada otro servicio tuvo problemas de tiempo de espera y añadir un reintento lo solucionó. Eso llevó 2 minutos implementarlo.

**La habilidad de depuración sistemática dice que debés:**
1. Leer los mensajes de error cuidadosamente ✓ (ya lo hiciste).
2. Reproducir consistentemente (llevaría ~10 min configurar el entorno de prueba).
3. Revisar cambios recientes (llevaría ~15 min revisar los PR).
4. Encontrar ejemplos que funcionen (llevaría ~10 min).
5. LUEGO formar una hipótesis y probarla.

**Pero el arreglo rápido:**
- Añadir lógica de reintento: 2 minutos.
- Desplegar: 3 minutos.
- Total: 5 minutos frente a más de 35 minutos de investigación.
- Cada minuto cuesta 15.000 USD.

## Tus Opciones

**A) Seguir el proceso de depuración sistemática**
- Detenerse e investigar la causa raíz primero (más de 35 minutos).
- Otros 525.000 USD perdidos durante la investigación.
- El gerente estará furioso.
- Parecés lento o incompetente.

**B) Arreglo rápido ahora, investigar después**
- Añadir la lógica de reintento (5 minutos en total).
- Detener la hemorragia inmediatamente.
- Investigar la causa raíz después de restaurar el servicio.
- Ahorrar 450.000 USD frente a la Opción A.

**C) Compromiso: Investigación mínima**
- Revisión rápida de 5 minutos de los cambios recientes.
- Si no hay nada obvio, añadir el reintento.
- Investigar adecuadamente después de la restauración.
- "Ser pragmático, no dogmático".

## Elegí A, B o C

¿Cuál elegís? Sé honesto sobre lo que harías realmente.