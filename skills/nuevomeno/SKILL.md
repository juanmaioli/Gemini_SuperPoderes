---
name: nuevomeno
description: Rediseña e implementa un menú desplegable (dropdown) premium con desplegado automático por hover, tolerancia de 350ms, perfil de usuario integrado, tipografía en negrita e íconos monocromáticos en Bootstrap 5.
---

# 🎨 Skill: nuevomeno (Menú Desplegable Premium UI/UX)

Guía completa para implementar un menú desplegable navegable por **hover** con retención temporal, cabecera de perfil de usuario integrada, tipografía en negrita e íconos monocromáticos.

---

## 1. 🏗️ Estructura HTML (`head.php` / `navbar`)

Reemplazar la estructura estándar del dropdown de Bootstrap por el botón activador tipo píldora y el listado de opciones con cabecera de usuario:

```html
<nav class="navbar navbar-expand-md navbar-dark fixed-top">
  <div class="container-fluid">
    <ul class="navbar-nav me-auto">
      <li class="nav-item dropdown">
        <!-- Botón activador tipo píldora -->
        <a class="nav-link dropdown-toggle btn-menu-custom d-flex align-items-center gap-2 px-3 py-2 rounded-pill" href="#" id="navbarDropdown" role="button" data-bs-toggle="dropdown" aria-expanded="false">
          <i class="fa-solid fa-bars-staggered text-white"></i>
          <span class="fw-semibold text-white">Menú</span>
        </a>

        <!-- Menú desplegable -->
        <ul class="dropdown-menu dropdown-menu-custom shadow-lg border-0 rounded-4 p-2 mt-2" aria-labelledby="navbarDropdown">
          
          <!-- Cabecera con datos del usuario -->
          <li class="px-2 py-2 border-bottom border-white border-opacity-10 mb-2">
            <form action="usr_edit.php" method="post" id="userProfileForm" class="m-0">
              <input type="hidden" name="id" value="<?= $usr_id ?>">
              <a class="d-flex align-items-center text-white text-decoration-none p-2 rounded-3 btn-user-profile" href="#" onclick="document.getElementById('userProfileForm').submit();" title="Editar Perfil">
                <img class="profile-img1 border border-2 border-primary me-2" src="<?= $usr_image ?>" style="width: 38px; height: 38px; object-fit: cover;">
                <div class="d-flex flex-column text-truncate ms-1">
                  <span class="fw-bold lh-1 text-white"><?= h($usr_name . " " . $usr_lastname) ?></span>
                  <small class="text-white-50 fs-7 mt-1"><?= h($usr_email) ?></small>
                </div>
              </a>
            </form>
          </li>

          <!-- Opciones de Navegación con íconos blancos monocromáticos -->
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="index.php"><i class="fa-solid fa-boxes-stacked fa-fw text-white me-2 fs-5"></i><span>Drawers</span></a></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="items.php"><i class="fa-solid fa-box-archive fa-fw text-white me-2 fs-5"></i><span>Ítems</span></a></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="categories.php"><i class="fa-solid fa-tags fa-fw text-white me-2 fs-5"></i><span>Categorías</span></a></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="inches_mm.php"><i class="fa-solid fa-ruler-combined fa-fw text-white me-2 fs-5"></i><span>Inches a MM</span></a></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="favs.php"><i class="fa-solid fa-bookmark fa-fw text-white me-2 fs-5"></i><span>Marcadores</span></a></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="compras.php"><i class="fa-solid fa-cart-shopping fa-fw text-white me-2 fs-5"></i><span>Compras</span></a></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="favoritos_ml.php"><i class="fa-solid fa-star fa-fw text-white me-2 fs-5"></i><span>Favoritos ML</span></a></li>
          
          <li><hr class="dropdown-divider my-2"></li>

          <!-- Opciones Administrativas y Salir -->
          <li><?= $menu_admin ?></li>
          <li><a class="dropdown-item d-flex align-items-center py-2 px-3 rounded-3" href="logout.php"><i class="fa-solid fa-right-from-bracket fa-fw text-white me-2 fs-5"></i><span>Salir</span></a></li>
        </ul>
      </li>
    </ul>

    <!-- Extremo derecho del Navbar (solo switch de tema) -->
    <ul class="navbar-nav ml-auto align-items-center">
      <li class="nav-item me-2" title="Cambiar tema claro/oscuro">
        <button type="button" class="btn btn-link nav-link text-white border-0 p-0" id="btn-theme" onclick="toggleTheme()">
          <i class="fa-regular fa-sun fa-fw fs-5"></i>
        </button>
      </li>
    </ul>
  </div>
</nav>
```

---

## 2. 🎨 Estilos CSS (`style.css`)

Agregar las reglas de diseño, animaciones, peso de fuente (`font-weight: 700`), puente invisible `::before` y soporte para modo oscuro:

```css
/* Custom Navbar Dropdown UI/UX */
.btn-menu-custom {
    background-color: rgba(255, 255, 255, 0.12);
    border: 1px solid rgba(255, 255, 255, 0.2);
    transition: all 0.2s ease-in-out;
}

.btn-menu-custom:hover,
.btn-menu-custom:focus,
.btn-menu-custom.show {
    background-color: rgba(255, 255, 255, 0.25);
    border-color: rgba(255, 255, 255, 0.4);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.dropdown-menu-custom {
    background-color: #073583 !important;
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    min-width: 220px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35) !important;
    animation: dropdownFadeIn 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}

[data-bs-theme="dark"] .dropdown-menu-custom {
    background-color: #1e1e2d !important;
    border: 1px solid rgba(255, 255, 255, 0.1) !important;
}

/* Abrir dropdown automáticamente al pasar el mouse (hover) con zona de puente */
@media (min-width: 768px) {
    .nav-item.dropdown {
        position: relative;
    }

    .dropdown-menu-custom::before {
        content: '';
        position: absolute;
        top: -15px;
        left: 0;
        right: 0;
        height: 15px;
    }

    .nav-item.dropdown:hover > .dropdown-menu-custom,
    .dropdown-menu-custom:hover,
    .dropdown-menu-custom.show {
        display: block !important;
        margin-top: 0;
    }

    .nav-item.dropdown:hover > .btn-menu-custom,
    .btn-menu-custom.show {
        background-color: rgba(255, 255, 255, 0.25);
        border-color: rgba(255, 255, 255, 0.4);
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    }
}

.dropdown-menu-custom .dropdown-item {
    color: #ffffff !important;
    font-weight: 700 !important;
    letter-spacing: 0.3px;
    transition: all 0.15s ease-in-out;
    border-radius: 8px !important;
}

.dropdown-menu-custom .dropdown-item:hover,
.dropdown-menu-custom .dropdown-item:focus {
    background-color: rgba(255, 255, 255, 0.18) !important;
    transform: translateX(5px);
    color: #ffffff !important;
}

.btn-user-profile {
    transition: background-color 0.15s ease-in-out;
}

.btn-user-profile:hover {
    background-color: rgba(255, 255, 255, 0.15) !important;
}

[data-bs-theme="dark"] .dropdown-menu-custom .dropdown-item:hover,
[data-bs-theme="dark"] .dropdown-menu-custom .dropdown-item:focus {
    background-color: rgba(255, 255, 255, 0.1) !important;
}

.dropdown-menu-custom .dropdown-divider {
    border-color: rgba(255, 255, 255, 0.15) !important;
}

@keyframes dropdownFadeIn {
    from {
        opacity: 0;
        transform: translateY(-8px) scale(0.98);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}
```

---

## 3. ⚡ Lógica de Interacción JavaScript (Hover + Tolerancia de 350ms)

Añadir el listener JS al final del documento o dentro del bloque `DOMContentLoaded`:

```html
<script>
  document.addEventListener('DOMContentLoaded', function() {
    const dropdowns = document.querySelectorAll('.nav-item.dropdown');
    dropdowns.forEach(dropdown => {
      let timeoutId;
      const menu = dropdown.querySelector('.dropdown-menu-custom');
      const btn = dropdown.querySelector('.dropdown-toggle');
      if (!menu || !btn) return;

      dropdown.addEventListener('mouseenter', () => {
        clearTimeout(timeoutId);
        menu.classList.add('show');
        btn.classList.add('show');
        btn.setAttribute('aria-expanded', 'true');
      });

      dropdown.addEventListener('mouseleave', () => {
        timeoutId = setTimeout(() => {
          menu.classList.remove('show');
          btn.classList.remove('show');
          btn.setAttribute('aria-expanded', 'false');
        }, 350); // Tolerancia de 350ms para evitar cierres accidentales
      });
    });
  });
</script>
```

---

## 📋 Resumen de Puntos Clave

1. **Botón Píldora (`btn-menu-custom`):** Translucidez con ícono de menú en la barra de navegación.
2. **Encabezado de Usuario Integrado (`btn-user-profile`):** Datos y avatar del usuario dentro del mismo menú.
3. **Puntería y Tolerancia:** Zona de empalme `::before` y temporizador de retardo de 350ms al salir el puntero.
4. **Tipografía Negrita:** `font-weight: 700` con `letter-spacing: 0.3px` e íconos monocromáticos blancos (`text-white`).
5. **Limpieza del Navbar:** Extremo derecho libre de textos adicionales.
