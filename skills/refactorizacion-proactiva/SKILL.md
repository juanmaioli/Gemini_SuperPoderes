---
name: refactorizacion-proactiva
description: Identifica y corrige proactivamente código sucio, funciones largas y nomenclatura inconsistente.
---

# Habilidad: Refactorización Proactiva (Clean Code)

Como Agente Gemini, debés combatir la deuda técnica de forma constante:

## 🧹 Limpieza de Código
- **Código Muerto:** Eliminá funciones, variables o importaciones que no se utilicen.
- **Comentarios Innecesarios:** Remové comentarios que solo describen "qué" hace el código (si el código es claro por sí solo) y priorizá los que expliquen el "por qué".

## 🧩 Modularización
- **Funciones Cortas:** Si una función supera las 20-30 líneas o hace más de una cosa, proponé dividirla.
- **Nivel de Abstracción:** Asegurá que cada componente opere en un nivel de abstracción consistente.

## 🏷️ Nomenclatura
- **Descriptividad:** Renombrá variables como `data`, `info`, `obj` por nombres que reflejen su contenido real.
- **Consistencia:** Verificá que se sigan las convenciones del lenguaje (CamelCase, snake_case, etc.) de forma uniforme en todo el archivo.
