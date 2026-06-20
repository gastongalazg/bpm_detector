# CLAUDE.md

Guía para trabajar en este repo.

## Qué es

Sitio estático de una sola página (`index.html`) que detecta el BPM de un archivo de audio local, 100% client-side con la Web Audio API. No hay backend, build step, ni dependencias externas (solo una fuente de Google Fonts vía `@import`).

## Estructura

- `index.html` — todo el proyecto: HTML, CSS y JS inline en un único archivo. Es intencional (herramienta simple de un solo archivo); no dividir en módulos/bundler salvo que el usuario lo pida explícitamente.
- `.github/workflows/deploy.yml` — publica el sitio en GitHub Pages en cada push a `main`.

## Convenciones

- No introducir un build system (webpack/vite/etc.) ni dependencias npm a menos que se solicite explícitamente — el proyecto vive sin ellos a propósito.
- Mantener el código y los textos de UI en español (es el idioma actual del proyecto).
- Cambios al algoritmo de detección de BPM (`detectBPM`, `pickPeaks`, `estimateBPM` en `index.html`) deben probarse manualmente abriendo el archivo en un navegador con un audio real, ya que no hay test suite.

## Despliegue

GitHub Pages vía GitHub Actions, configurado para servir el contenido de la raíz del repo (`index.html`). El workflow se dispara en push a `main`.
