# BPM Detector

Herramienta web de una sola página para detectar el tempo (BPM) de un archivo de audio, 100% en el navegador — sin backend ni envío de datos.

🔗 **Demo:** https://gastongalazg.github.io/bpm_detector/

## Cómo funciona

Todo el análisis ocurre en el cliente usando la Web Audio API:

1. **Filtro low-pass** (~150 Hz) para aislar la energía de kick/bajo.
2. **Envolvente de energía** calculada en ventanas de 10 ms (RMS).
3. **Detección de peaks** con umbral adaptativo (media + 0.8 desv. estándar) y separación mínima de 250 ms.
4. **Intervalos entre onsets** convertidos a candidatos de BPM, normalizados al rango 60–200.
5. **Histograma suavizado** para elegir el BPM más probable.

También dibuja la forma de onda del archivo y anima un pulso visual al tempo detectado.

## Formatos soportados

- ✅ Archivo local: MP3, WAV, OGG, FLAC, AAC (máx. 50 MB), arrastrando o seleccionando el archivo.
- ⚠️ Spotify: no soportado (DRM). Alternativas: API de Spotify (`audio-features`) o [Tunebat.com](https://tunebat.com).
- ⚠️ YouTube: no soportado directamente. Descargar el audio primero (p. ej. con `yt-dlp`) y analizarlo aquí.

## Uso local

No requiere build ni dependencias. Basta abrir `index.html` en un navegador, o servirlo con cualquier servidor estático:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Despliegue

El sitio se publica automáticamente en GitHub Pages mediante GitHub Actions (`.github/workflows/deploy.yml`) en cada push a `main`.

## Stack

HTML + CSS + JavaScript vanilla. Sin frameworks, sin dependencias, sin build step.
