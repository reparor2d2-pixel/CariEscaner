# ScanPro Móvil — GitHub Pages

Aplicación HTML5/PWA para escanear documentos desde el teléfono.

## Cambios principales de esta versión

- Interfaz por etapas, sin página larga ni retorno accidental a la cámara por scroll.
- Flujo guiado: Inicio → Modo → Cámara → Edición → Revisión → Guardado.
- Captura automática de una sola toma: al detectar estabilidad, captura y detiene la cámara.
- Captura manual disponible en cada nueva página.
- Corrección de perspectiva con cuatro esquinas ajustables.
- Filtros Auto, Fotocopia, Blanco y negro, Grises, Color vivo y Original.
- Opción para agregar otra página al mismo documento.
- Opción para adjuntar otro documento antes de finalizar.
- Revisión y edición de páginas antes de exportar.
- Exportación PDF multipágina y JPG.
- PWA instalable desde GitHub Pages.

## Publicar en GitHub Pages

1. Sube todo el contenido de esta carpeta a la raíz del repositorio.
2. En GitHub abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/(root)`.
5. Guarda y abre la dirección HTTPS que entrega GitHub Pages.

## Actualización desde una versión anterior

Reemplaza `index.html` y `service-worker.js` por los de esta versión. También puedes reemplazar todo el contenido del repositorio. El service worker usa un nombre de caché nuevo para forzar la actualización.

En iPhone, si ves todavía una versión anterior instalada, cierra la PWA completamente y vuelve a abrirla. Si fuera necesario, elimina el acceso de pantalla de inicio y añádelo nuevamente desde Safari.
