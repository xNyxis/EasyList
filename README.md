# TKD GRID

Aplicación web instalable (PWA) para gestionar cuadrantes, horarios y deportistas de competiciones de Taekwondo.
Archivos: index.html (toda la app), manifest.json, service-worker.js, iconos PNG.

## Probar en local
Un service worker necesita http(s), no funciona abriendo el archivo directamente:
    cd tkd-grid && python3 -m http.server 8080
y abre http://localhost:8080

## Publicar gratis (elige una)
- Netlify Drop: entra en app.netlify.com/drop y arrastra la carpeta tkd-grid.
- Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets > sube la carpeta.
- GitHub Pages: sube los archivos a un repositorio > Settings > Pages > Deploy from branch (main, raíz).

## Instalar en iPhone
Abre la URL en Safari > Compartir > "Añadir a pantalla de inicio". La primera vez hace falta conexión
(carga jsPDF desde cdnjs); después funciona sin conexión.

## Notas
- Los datos se guardan en IndexedDB del dispositivo. Usa "⋯ > Exportar copia" para respaldos.
- Logo del PDF: "⋯ > Logo del PDF (PNG)". Sin logo se escribe el texto TAEKWONDO RUBÉN HITA.
