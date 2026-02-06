---
name: espera-condicional
description: Evitá tiempos de espera fijos en las pruebas; esperá por la condición real.
---

# Espera Basada en Condiciones

Como Agente Gemini, cuando escribas pruebas asíncronas:

1. **No adivines:** Evitá usar `sleep` o `setTimeout` con valores arbitrarios.
2. **Esperá por la condición:** Usá un bucle de sondeo (polling) que verifique si el estado deseado se ha alcanzado.
3. **Tiempo de espera (Timeout):** Siempre incluí un límite máximo de espera para evitar bucles infinitos.
4. **Mensajes claros:** Si falla por tiempo de espera, informá qué condición se estaba esperando.
