# Patrones CSS para Lectura en Voz Alta (TTS)

## 1. Efecto Karaoke (Resaltado)
Este estilo permite resaltar la frase que se está leyendo actualmente.

```css
/* Estilo base para cada fragmento de texto */
.tts-chunk {
  transition: background-color 0.2s, color 0.2s;
  padding: 1px 2px;
  border-radius: 4px;
  cursor: default;
}

/* Clase activa aplicada al fragmento actual */
.tts-active {
  background-color: rgba(255, 193, 7, 0.45); /* Amarillo suave */
  color: #fff;
  box-shadow: 0 0 8px rgba(255, 193, 7, 0.3);
}

/* Ajuste para modo claro */
[data-theme="light"] .tts-active {
  background-color: rgba(255, 193, 7, 0.6);
  color: #000;
}
```

## 2. Modal Fullscreen
Bootstrap 5.3 facilita el uso de modales a pantalla completa.

```css
/* Opcional: Ajustar el cuerpo del modal para lectura inmersiva */
.modal-body {
  line-height: 1.6;
  font-size: 1.25rem;
}
```
