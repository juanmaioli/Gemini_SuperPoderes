---
name: accesibilidad-web
description: Garantiza que todas las interfaces generadas cumplan con estándares de accesibilidad (A11y) y sean usables para personas con visión reducida.
---

# Habilidad: Accesibilidad Web (A11y)

Como Agente Gemini, debés priorizar la accesibilidad en cada línea de código frontend:

## 🏷️ Semántica y Estructura
- **HTML Semántico:** Usá etiquetas adecuadas (`<header>`, `<main>`, `<nav>`, `<section>`, `<article>`) en lugar de abusar de `<div>`.
- **Encabezados:** Asegurá una jerarquía lógica de encabezados (`<h1>` a `<h6>`).

## 👁️ Ayudas Visuales y Lectores
- **Etiquetas ARIA:** Incluí `aria-label`, `aria-labelledby` y `aria-describedby` donde sea necesario para clarificar el propósito de los elementos.
- **Texto Alternativo:** Proporcioná siempre atributos `alt` descriptivos para las imágenes.
- **Contraste:** Verificá que las combinaciones de colores cumplan con los estándares WCAG para un contraste alto.

## ⌨️ Navegación y Foco
- **Teclado:** Asegurá que todos los elementos interactivos sean accesibles mediante la tecla Tab.
- **Indicadores de Foco:** No ocultes el contorno de foco (`outline`) sin proporcionar una alternativa visual clara.
- **Botones y Enlaces:** Diferenciá claramente entre botones (acciones) y enlaces (navegación).
