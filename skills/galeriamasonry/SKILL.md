---
name: galeriamasonry
description: Habilidad para implementar o actualizar una galería de imágenes estilo Pinterest (Masonry/Packery) interactiva con imágenes fluidas, columnas de ancho variable (1, 2 o 3 columnas), distribución pseudo-aleatoria, lightbox modal con navegación por teclado, botón de enlace externo y cierre al hacer clic fuera.
---

# 🖼️ Habilidad: Galería Masonry/Packery estilo Pinterest

Esta habilidad guía en la creación o actualización de una galería de imágenes responsiva y fluida estilo Pinterest (con soporte para rellenar espacios vacíos vía Packery.js) y un visor modal (Lightbox) interactivo de alto contraste y accesibilidad.

---

## 1. 🔌 Dependencias de Librerías

Para lograr una correcta distribución de las imágenes con anchos mixtos sin dejar huecos en blanco, se deben incluir los siguientes scripts:

```html
<!-- Librerías de Pinterest Packery (CDN sin jQuery) -->
<script src="https://unpkg.com/imagesloaded@5/imagesloaded.pkgd.min.js"></script>
<script src="https://unpkg.com/packery@2/dist/packery.pkgd.min.js"></script>
```

---

## 2. 🧱 Estructura HTML de la Grilla (con anchos mixtos)

La grilla debe contener un sizer de columnas (`.masonry-grid-sizer`) y elementos con clases dinámicas para definir anchos de 1, 2 o 3 columnas:

```html
<% 
  // Opcional: Generador pseudo-aleatorio determinista para variar los anchos de forma orgánica
  function getHashCode(str) {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
      hash = str.charCodeAt(i) + ((hash << 5) - hash);
    }
    return Math.abs(hash);
  }
%>

<div class="masonry-grid" id="masonryGrid">
  <!-- Sizer de ancho de columna para cálculo dinámico responsivo -->
  <div class="masonry-grid-sizer"></div>
  
  <!-- Elemento de la grilla (repetible) -->
  <% images.forEach((img, idx) => { %>
    <% 
      const hash = getHashCode(img.url);
      let widthClass = ''; // Ancho estándar (1 columna)
      
      if (img.type === 'Fondo') {
        const mod = hash % 10;
        if (mod < 2) {
          widthClass = 'grid-item-triple'; // 3 columnas (20%)
        } else if (mod < 7) {
          widthClass = 'grid-item-double'; // 2 columnas (50%)
        }
      } else if (img.type === 'Póster') {
        widthClass = (hash % 7 === 0) ? 'grid-item-double' : ''; // 15% de pósteres a 2 columnas
      }
    %>
    <div class="masonry-grid-item <%= widthClass %>" onclick="openPhotoLightbox(<%= idx %>)">
      <div class="masonry-card rounded-3 overflow-hidden position-relative shadow-sm">
        <img src="<%= img.url %>" alt="Imagen <%= idx + 1 %>" class="w-100 h-auto d-block">
        
        <!-- Capa overlay con botones y metadatos en hover -->
        <div class="masonry-overlay d-flex flex-column justify-content-between p-3 position-absolute top-0 start-0 w-100 h-100">
          <div class="text-end">
            <a href="<%= img.url %>" target="_blank" onclick="event.stopPropagation();" class="btn btn-sm btn-dark bg-opacity-75 border-0 rounded-circle d-inline-flex align-items-center justify-content-center" style="width: 32px; height: 32px;">
              <span>↗</span>
            </a>
          </div>
          <div class="text-start">
            <span class="badge bg-dark bg-opacity-75 border border-secondary border-opacity-25 py-1 px-2">
              <%= img.type %> <%= idx + 1 %>
            </span>
          </div>
        </div>
      </div>
    </div>
  <% }) %>
</div>
```

---

## 3. 🖼️ Estructura HTML del Lightbox Modal

Este modal proporciona el visor de la fotografía ampliada con controles de navegación, contador, botón para abrir en pestaña nueva y fondo desenfocado:

```html
<div class="modal fade" id="photoLightboxModal" tabindex="-1" aria-hidden="true">
  <div class="modal-dialog modal-dialog-centered modal-xl">
    <div class="modal-content bg-transparent border-0 shadow-none text-white">
      <div class="modal-body p-0 position-relative text-center d-flex flex-column align-items-center justify-content-center">
        <!-- Botón para cerrar -->
        <button type="button" class="btn-close btn-close-white position-absolute top-0 end-0 m-3" data-bs-dismiss="modal" aria-label="Cerrar" style="z-index: 1050; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.8));"></button>
        
        <!-- Contenedor principal del visualizador con navegación lateral -->
        <div class="d-flex align-items-center justify-content-between w-100" style="max-height: 85vh;">
          <!-- Flecha izquierda -->
          <button class="btn btn-link text-white p-2 border-0" id="lightboxPrevBtn" onclick="navigateLightbox(-1)" style="font-size: 2.5rem; text-shadow: 0 2px 4px rgba(0,0,0,0.8); z-index: 1040; text-decoration: none;">
            ◀
          </button>
          
          <!-- Imagen ampliada -->
          <div class="mx-auto overflow-hidden rounded-4 shadow-lg border border-secondary border-opacity-10 bg-black bg-opacity-75" style="max-width: 80%; max-height: 80vh;">
            <img id="lightboxImg" src="" alt="Foto ampliada" class="img-fluid object-fit-contain" style="max-height: 80vh; transition: opacity 0.2s ease;">
          </div>
          
          <!-- Flecha derecha -->
          <button class="btn btn-link text-white p-2 border-0" id="lightboxNextBtn" onclick="navigateLightbox(1)" style="font-size: 2.5rem; text-shadow: 0 2px 4px rgba(0,0,0,0.8); z-index: 1040; text-decoration: none;">
            ▶
          </button>
        </div>
        
        <!-- Barra de estado y herramientas inferior -->
        <div class="mt-3 bg-dark bg-opacity-75 py-2 px-4 rounded-pill border border-secondary border-opacity-25 d-flex align-items-center gap-3" style="backdrop-filter: blur(10px);">
          <span id="lightboxIndexLabel" class="text-white fw-medium fs-6">Foto X de Y</span>
          <span class="text-white-50">|</span>
          <a href="" id="lightboxExternalLink" target="_blank" class="lightbox-external-link text-decoration-none d-inline-flex align-items-center gap-1 small text-white" title="Abrir en pestaña nueva">
            <span>↗</span>
            <span>Abrir en pestaña nueva</span>
          </a>
        </div>
      </div>
    </div>
  </div>
</div>
```

---

## 4. 🎨 Estilos CSS (Packery, Cuadrícula y Lightbox)

Las reglas CSS para configurar el diseño multi-columna responsivo de 1, 2 y 3 columnas, los efectos en hover y el desenfoque estilo Glassmorphism:

```css
/* Pinterest Grid Layout */
.masonry-grid {
  width: 100%;
  margin: 0 auto;
}

/* Ancho por defecto (1 columna en móviles): 2 columnas */
.masonry-grid-sizer,
.masonry-grid-item {
  width: calc((100% - 15px) / 2);
}

/* Tablets (>=768px): 3 columnas */
@media (min-width: 768px) {
  .masonry-grid-sizer,
  .masonry-grid-item {
    width: calc((100% - 30px) / 3);
  }
}

/* Escritorio mediano (>=992px): 5 columnas */
@media (min-width: 992px) {
  .masonry-grid-sizer,
  .masonry-grid-item {
    width: calc((100% - 60px) / 5);
  }
}

/* Escritorio grande (>=1200px): 7 columnas */
@media (min-width: 1200px) {
  .masonry-grid-sizer,
  .masonry-grid-item {
    width: calc((100% - 90px) / 7);
  }
}

.masonry-grid-item {
  float: left;
  margin-bottom: 15px;
}

/* Elementos de doble ancho (2 columnas) */
.grid-item-double {
  width: 100% !important;
}
@media (min-width: 768px) {
  .grid-item-double {
    width: calc(((100% - 30px) / 3) * 2 + 15px) !important;
  }
}
@media (min-width: 992px) {
  .grid-item-double {
    width: calc(((100% - 60px) / 5) * 2 + 15px) !important;
  }
}
@media (min-width: 1200px) {
  .grid-item-double {
    width: calc(((100% - 90px) / 7) * 2 + 15px) !important;
  }
}

/* Elementos de triple ancho (3 columnas) */
.grid-item-triple {
  width: 100% !important;
}
@media (min-width: 992px) {
  .grid-item-triple {
    width: calc(((100% - 60px) / 5) * 3 + 30px) !important;
  }
}
@media (min-width: 1200px) {
  .grid-item-triple {
    width: calc(((100% - 90px) / 7) * 3 + 30px) !important;
  }
}

/* Estilos de la tarjeta en la grilla */
.masonry-card {
  cursor: pointer;
  background-color: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.08) !important;
  transition: transform 0.25s cubic-bezier(0.165, 0.84, 0.44, 1), box-shadow 0.25s cubic-bezier(0.165, 0.84, 0.44, 1), border-color 0.25s ease;
}
.masonry-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.4);
  border-color: var(--bs-purple) !important;
}
.masonry-card img {
  transition: filter 0.25s ease;
}
.masonry-card:hover img {
  filter: brightness(0.85);
}
.masonry-overlay {
  opacity: 0;
  background: linear-gradient(to bottom, rgba(0,0,0,0.4) 0%, rgba(0,0,0,0) 40%, rgba(0,0,0,0) 60%, rgba(0,0,0,0.6) 100%);
  transition: opacity 0.25s ease;
}
.masonry-card:hover .masonry-overlay {
  opacity: 1;
}

/* Efecto Blur / Desenfoque de fondo en el modal */
#photoLightboxModal {
  backdrop-filter: blur(8px);
  background-color: rgba(0, 0, 0, 0.4);
}
```

---

## 5. ⚙️ Lógica de Control JavaScript (con Packery.js)

Código encargado de inicializar la grilla Packery de forma segura (una vez cargados los archivos de imagen) y coordinar el comportamiento del Lightbox:

```javascript
// Matriz global con las URLs de las imágenes
let artistImages = []; // Rellenar dinámicamente con las URLs de las imágenes
let currentPhotoIndex = 0;
let photoLightboxModalInstance = null;

// Inicialización de Packery segura con imagesLoaded
document.addEventListener('DOMContentLoaded', () => {
  const grid = document.querySelector('#masonryGrid');
  if (grid) {
    imagesLoaded(grid, () => {
      new Packery(grid, {
        itemSelector: '.masonry-grid-item',
        columnWidth: '.masonry-grid-sizer',
        percentPosition: true,
        gutter: 15
      });
    });
  }
});

// Abrir el visor modal
function openPhotoLightbox(index) {
  currentPhotoIndex = index;
  const imgUrl = artistImages[currentPhotoIndex];
  
  const lightboxImg = document.getElementById('lightboxImg');
  const indexLabel = document.getElementById('lightboxIndexLabel');
  const externalLink = document.getElementById('lightboxExternalLink');
  if (!lightboxImg || !indexLabel) return;
  
  lightboxImg.src = imgUrl;
  indexLabel.textContent = `Imagen ${currentPhotoIndex + 1} de ${artistImages.length}`;
  if (externalLink) externalLink.href = imgUrl;
  
  if (!photoLightboxModalInstance) {
    const modalEl = document.getElementById('photoLightboxModal');
    photoLightboxModalInstance = new bootstrap.Modal(modalEl);
    
    // Cerrar modal al hacer clic en cualquier zona vacía (fuera de la imagen y de los controles)
    modalEl.addEventListener('click', (e) => {
      const isClickOnInteractive = e.target.closest('#lightboxImg') || 
                                   e.target.closest('#lightboxPrevBtn') || 
                                   e.target.closest('#lightboxNextBtn') ||
                                   e.target.closest('#lightboxIndexLabel') ||
                                   e.target.closest('#lightboxExternalLink') ||
                                   e.target.closest('.rounded-pill');
      if (!isClickOnInteractive) {
        photoLightboxModalInstance.hide();
      }
    });
  }
  
  photoLightboxModalInstance.show();
}

// Navegar entre fotos
function navigateLightbox(direction) {
  if (artistImages.length <= 1) return;
  
  const lightboxImg = document.getElementById('lightboxImg');
  const indexLabel = document.getElementById('lightboxIndexLabel');
  const externalLink = document.getElementById('lightboxExternalLink');
  if (!lightboxImg || !indexLabel) return;
  
  currentPhotoIndex = (currentPhotoIndex + direction + artistImages.length) % artistImages.length;
  const nextImgUrl = artistImages[currentPhotoIndex];
  
  lightboxImg.style.opacity = '0';
  setTimeout(() => {
    lightboxImg.src = nextImgUrl;
    indexLabel.textContent = `Imagen ${currentPhotoIndex + 1} de ${artistImages.length}`;
    if (externalLink) externalLink.href = nextImgUrl;
    lightboxImg.style.opacity = '1';
  }, 150);
}

// Navegación por teclado (Flechas izquierda y derecha)
document.addEventListener('keydown', (e) => {
  const photoModalEl = document.getElementById('photoLightboxModal');
  const isPhotoModalOpen = photoModalEl && photoModalEl.classList.contains('show');
  
  if (isPhotoModalOpen) {
    if (e.key === 'ArrowRight') {
      e.preventDefault();
      navigateLightbox(1);
    } else if (e.key === 'ArrowLeft') {
      e.preventDefault();
      navigateLightbox(-1);
    }
  }
});
```
