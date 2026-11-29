# Calculadora EV — PWA para Android

## Qué incluye
- Calculadora de momio decimal, break-even, probabilidad implícita, edge, ganancia neta, EV, ROI y momio justo.
- Kelly completo y medio Kelly como referencia matemática (no como recomendación).
- Cálculo No-Vig opcional usando el momio del resultado contrario.
- Diseño móvil, modo instalable y caché para uso sin conexión después de la primera carga.

## Para instalarla en Android
Una PWA necesita publicarse en un sitio HTTPS. La forma sencilla es GitHub Pages:

1. Crea una cuenta o inicia sesión en GitHub.
2. Crea un repositorio nuevo, por ejemplo `calculadora-ev`.
3. Sube todos los archivos de esta carpeta a la raíz del repositorio.
4. En GitHub abre **Settings → Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
6. Espera a que GitHub publique la página. La dirección será similar a `https://TU-USUARIO.github.io/calculadora-ev/`.
7. Abre esa dirección en Chrome desde tu Android.
8. Pulsa el menú de tres puntos y elige **Instalar aplicación** o **Añadir a pantalla principal**.

El nombre y el ícono aparecerán en la pantalla de inicio. Tras abrirla una vez con internet, la calculadora puede funcionar sin conexión.

## Importante
- El campo de momio contrario solo se usa para No-Vig si ambos momios pertenecen al mismo mercado y a la misma línea.
- La probabilidad del modelo la introduces tú; la calculadora no predice partidos.
- El EV positivo depende de que tu estimación sea razonablemente precisa.
- Kelly puede sugerir fracciones grandes si la probabilidad está mal estimada. No lo uses como instrucción automática para apostar.

## Archivos
- `index.html`: aplicación.
- `manifest.webmanifest`: configuración de instalación.
- `sw.js`: funcionamiento offline.
- `icon-192.png` y `icon-512.png`: íconos de la app.
