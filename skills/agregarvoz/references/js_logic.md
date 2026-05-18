# Lógica JS para Síntesis de Voz (Web Speech API)

## 1. Función Principal de Lectura (con Fragmentación)
Es crucial dividir el texto en fragmentos (chunks) para evitar que la API se bloquee con textos largos y para permitir el resaltado sincronizado.

```javascript
function leerTexto(texto, container, config = {}) {
  const { 
    voiceName, 
    rate = 1.1, 
    pitch = 1.0, 
    onEndCallback 
  } = config;

  // 1. Limpiar y fragmentar el texto
  const audioChunks = [];
  const allSpans = [];
  container.innerHTML = '';

  const sentences = texto.match(/[^.!?\n]+[.!?\n]*/g) || [texto];
  
  sentences.forEach(s => {
    const cleanText = s.trim();
    if (cleanText.length > 0) {
      const span = document.createElement('span');
      span.className = 'tts-chunk';
      span.innerText = s;
      container.appendChild(span);
      allSpans.push(span);
      audioChunks.push(cleanText);
    }
  });

  // 2. Control de reproducción
  window.speechSynthesis.cancel();
  let chunkIndex = 0;

  function hablarSiguiente() {
    if (chunkIndex >= audioChunks.length) {
      if (onEndCallback) onEndCallback();
      return;
    }

    // Feedback visual
    allSpans.forEach(s => s.classList.remove('tts-active'));
    allSpans[chunkIndex].classList.add('tts-active');
    allSpans[chunkIndex].scrollIntoView({ behavior: 'smooth', block: 'center' });

    const utterance = new SpeechSynthesisUtterance(audioChunks[chunkIndex]);
    
    // Configuración
    const voices = window.speechSynthesis.getVoices();
    const voice = voices.find(v => v.name === voiceName);
    if (voice) utterance.voice = voice;
    utterance.rate = rate;
    utterance.pitch = pitch;

    utterance.onend = () => {
      chunkIndex++;
      hablarSiguiente();
    };

    window.speechSynthesis.speak(utterance);
  }

  setTimeout(hablarSiguiente, 150);
}
```

## 2. Carga Dinámica de Voces
```javascript
function cargarVoces(selectElement) {
  const voices = window.speechSynthesis.getVoices();
  const spanishVoices = voices.filter(v => v.lang.startsWith('es'));
  
  selectElement.innerHTML = '';
  spanishVoices.forEach(voice => {
    const option = document.createElement('option');
    option.textContent = `${voice.name} (${voice.lang})`;
    option.value = voice.name;
    if (voice.lang === 'es-AR') option.selected = true;
    selectElement.appendChild(option);
  });
}
```
