# Estructura HTML para TTS

## 1. Panel de Configuración (Página Principal)
Un diseño minimalista para que el usuario personalice la voz.

```html
<div class="row align-items-center">
  <div class="col-md-4">
    <div class="input-group input-group-sm">
      <span class="input-group-text border-0 bg-transparent">🎙️ Voz</span>
      <select id="voiceSelect" class="form-select border-0 bg-transparent fw-bold text-decoration-underline"></select>
    </div>
  </div>
  <div class="col-md-2">
    <div class="d-flex align-items-center gap-2">
      <small>⏩ Vel:</small>
      <input type="range" id="rateRange" class="form-range" min="0.5" max="2" step="0.1" value="1.1">
    </div>
  </div>
  <div class="col-md-2">
    <div class="d-flex align-items-center gap-2">
      <small>🎵 Tono:</small>
      <input type="range" id="pitchRange" class="form-range" min="0.5" max="2" step="0.1" value="1">
    </div>
  </div>
</div>
```

## 2. Modal Fullscreen para Lectura
```html
<div class="modal fade" id="modalLectura" tabindex="-1">
  <div class="modal-dialog modal-fullscreen">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Escuchando...</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body text-center p-5">
        <div class="container" style="max-width: 800px;">
          <h1 id="modalTitular" class="fw-bold"></h1>
          <div id="modalCuerpo" class="fs-4 text-start"></div>
        </div>
      </div>
    </div>
  </div>
</div>
```
