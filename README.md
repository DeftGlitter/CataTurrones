# Cata de turrones

App web para catar turrones: haz una foto de cada turrón, que cada catador le ponga una nota del 1 al 10 y la app calcula la media y muestra un ranking con podio.

## Cómo se usa

1. **Añadir turrón**: foto (cámara o galería) y nombre.
2. **Votar**: toca un turrón, escribe tu nombre y elige una nota del 1 al 10. Si votas otra vez con el mismo nombre, tu nota se cambia y no cuenta dos veces.
3. **Ranking**: ordenado por la nota media. Los tres primeros salen en el podio.

## Dónde se guardan los datos

- **Como artifact en claude.ai**: los datos se guardan en línea y los comparten todas las personas que abren la página.
- **Abriendo `index.html` en cualquier otro sitio** (en local o en GitHub Pages): funciona en **modo local** y guarda los datos en el navegador (localStorage). Solo los ves en ese dispositivo.

Todo está en un único archivo `index.html`, sin dependencias ni proceso de build.
