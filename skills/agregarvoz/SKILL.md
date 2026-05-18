---
name: agregarvoz
description: Guía para implementar funcionalidades de lectura en voz alta (Text-to-Speech) en aplicaciones web. Úsala cuando necesites agregar botones de narración, resaltado de texto en tiempo real (karaoke), selectores de voces o modales inmersivos de lectura.
---

# Habilidad: Agregar Voz (TTS)

Esta habilidad proporciona el flujo de trabajo y los patrones necesarios para integrar la **Web Speech API** de manera profesional y accesible.

## 🚀 Flujo de Trabajo

1.  **Analizar el Frontend**: Identificar el contenedor del texto que se desea leer (título, resumen, cuerpo).
2.  **Preparar la Interfaz**:
    - Agregar un botón de audio (ej: 🔊) cerca del contenido.
    - Opcional: Crear un modal fullscreen para una experiencia inmersiva. Ver [html_structure.md](references/html_structure.md).
3.  **Implementar Estilos**: Agregar las clases CSS para el resaltado del fragmento activo. Ver [css_patterns.md](references/css_patterns.md).
4.  **Desarrollar la Lógica JS**:
    - Implementar una función de lectura que fragmente el texto en sentencias (chunking). Esto evita latencias y errores de buffer.
    - Sincronizar el resaltado visual con la reproducción de cada audio chunk. Ver [js_logic.md](references/js_logic.md).
5.  **Configuración de Voz**:
    - Listar las voces disponibles en el sistema.
    - Permitir el ajuste de velocidad (`rate`) y tono (`pitch`).

## 🛠️ Recursos Disponibles

- **Estructura HTML**: [html_structure.md](references/html_structure.md) (Panel de voz y modales).
- **Lógica JS**: [js_logic.md](references/js_logic.md) (Fragmentación, carga de voces y control).
- **Estilos CSS**: [css_patterns.md](references/css_patterns.md) (Efecto karaoke).

## 💡 Consejos de Implementación

- **Chunking**: Siempre divide el texto por signos de puntuación (`.`, `!`, `?`, `\n`). La Web Speech API falla o tarda mucho en procesar strings de más de 200-300 caracteres.
- **Cancelación**: Asegúrate de ejecutar `window.speechSynthesis.cancel()` antes de iniciar una nueva lectura o al cerrar modales.
- **Sincronización**: Usa `utterance.onend` para disparar el siguiente fragmento y actualizar el resaltado visual.
- **Scroll**: Utiliza `element.scrollIntoView({ behavior: 'smooth', block: 'center' })` para que el texto activo siempre esté visible.
