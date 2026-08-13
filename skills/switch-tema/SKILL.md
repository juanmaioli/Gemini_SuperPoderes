---
name: switch-tema
description: >-
  Protocolo detallado paso a paso para implementar un switch de tema claro/oscuro premium con emojis, persistencia local (localStorage) y adaptabilidad completa de variables CSS en Bootstrap 5.3.
---

# 🌓 switch-tema

## Descripción
Esta habilidad establece las directrices técnicas y de diseño para implementar un selector de tema (claro y oscuro) premium, dinámico y accesible en cualquier aplicación web basada en **Bootstrap 5.3**. 

Permite alternar entre el modo oscuro (por defecto) y el modo claro a través del atributo nativo `data-bs-theme` de la etiqueta `<html>`, persistiendo la elección del usuario en disco local y adaptando armónicamente todos los elementos gráficos (vidrios, gradientes y contrastes) mediante variables CSS.

---

## Dependencias
*   **Bootstrap 5.3** (para soporte nativo de doble tema).
*   **Hoja de estilos personalizada** (`styles.css` u otra).
*   **Script de lógica cliente** (`app.js` u otro).

---

## Guía Rápida de Implementación

### 1. Marcado HTML Accesible (`index.html`)
El switch se maqueta utilizando las clases de Bootstrap dentro del contenedor del Header o barra de navegación.

```html
<!-- Selector de Tema con Emojis -->
<div class="form-check form-switch d-flex align-items-center gap-2 border border-secondary-subtle px-3 py-2 rounded-pill bg-body-tertiary shadow-sm m-0 cursor-pointer" title="Cambiar tema claro/oscuro" style="cursor: pointer;">
  <span class="fs-7 select-none" aria-hidden="true" style="user-select: none;">☀️</span>
  <input class="form-check-input ms-0 me-0" type="checkbox" id="theme-switch" role="switch" aria-label="Cambiar tema de la aplicación (claro u oscuro)" checked style="cursor: pointer;">
  <span class="fs-7 select-none" aria-hidden="true" style="user-select: none;">🌙</span>
</div>
```

---

### 2. Lógica JavaScript de Persistencia (`app.js`)
Agregá este bloque al inicio de la carga del documento (`DOMContentLoaded`) para gestionar la alternancia y la persistencia local.

```javascript
document.addEventListener('DOMContentLoaded', () => {
  const themeSwitch = document.getElementById('theme-switch');

  // 1. Cargar preferencia guardada o usar oscuro por defecto
  const savedTheme = localStorage.getItem('theme') || 'dark';
  document.documentElement.setAttribute('data-bs-theme', savedTheme);
  
  if (themeSwitch) {
    themeSwitch.checked = savedTheme === 'dark';
  }

  // 2. Escuchar el cambio en el switch
  if (themeSwitch) {
    themeSwitch.addEventListener('change', () => {
      const newTheme = themeSwitch.checked ? 'dark' : 'light';
      document.documentElement.setAttribute('data-bs-theme', newTheme);
      localStorage.setItem('theme', newTheme);
      console.log(`[Tema] Cambiado a modo ${newTheme}.`);
    });
  }
});
```

---

### 3. Adaptabilidad Visual Premium (`styles.css`)
Estructurá las variables del CSS para que se adapten de inmediato a ambos entornos mediante los selectores de tema de Bootstrap.

```css
/* Variables independientes del tema */
:root {
  --font-title: 'Outfit', 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  --font-body: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  --focus-ring-color: #38bdf8;
  --focus-ring-width: 3px;
}

/* Tema Oscuro (Predeterminado) */
[data-bs-theme="dark"] {
  --bg-gradient: linear-gradient(135deg, #12141c 0%, #1a1d29 100%);
  --border-color: rgba(255, 255, 255, 0.08);
  --card-bg: rgba(26, 29, 41, 0.65);
  --text-color: #e2e8f0;
  --text-active-color: #ffffff;
  
  --transcription-bg: #090b11;
  --transcription-border: rgba(255, 255, 255, 0.1);
  --transcription-text-color: #f1f5f9;
  
  --shadow-intensity: rgba(0, 0, 0, 0.25);
  --shadow-hover-intensity: rgba(0, 0, 0, 0.35);
}

/* Tema Claro */
[data-bs-theme="light"] {
  --bg-gradient: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  --border-color: rgba(0, 0, 0, 0.08);
  --card-bg: rgba(255, 255, 255, 0.85);
  --text-color: #334155;
  --text-active-color: #0f172a;
  
  --transcription-bg: #ffffff;
  --transcription-border: rgba(0, 0, 0, 0.1);
  --transcription-text-color: #1e293b;
  
  --shadow-intensity: rgba(15, 23, 42, 0.06);
  --shadow-hover-intensity: rgba(15, 23, 42, 0.1);
}

/* Aplicación de Variables Dinámicas */
body {
  font-family: var(--font-body);
  background: var(--bg-gradient);
  background-attachment: fixed;
  color: var(--text-color);
  min-height: 100vh;
  transition: background 0.3s ease, color 0.3s ease; /* Suaviza el cambio */
}

/* Tarjetas premium con sombras suaves adaptativas */
.card-premium {
  background: var(--card-bg);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid var(--border-color);
  border-radius: 24px;
  box-shadow: 0 10px 30px var(--shadow-intensity);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.card-premium:hover {
  border-color: rgba(129, 140, 248, 0.2);
  box-shadow: 0 15px 40px var(--shadow-hover-intensity);
}
```

---

## Errores Comunes a Evitar
1.  **Olvidar la transición (`transition`):** Si no aplicás transiciones fluidas de `background` y `color` en el cuerpo del documento, el cambio de tema producirá destellos visuales bruscos (molestos para disminuidos visuales).
2.  **No usar variables semánticas:** Dejar colores fijos (como `#fff` o `#000`) en elementos secundarios rompe la estética de uno de los dos modos. Siempre vinculá los colores a variables que cambien de acuerdo con `data-bs-theme`.
3.  **Falta de cursor pointer en el switch:** El elemento de input de tipo range o check-switch debe tener la clase `cursor: pointer` para facilitar la retroalimentación física e interactiva de uso.
