# Página web IMCI (versión estática)

Tres páginas: `index.html` (Inicio), `ofrecemos.html` y `mantenimiento.html`.
No usa Django ni base de datos. Las solicitudes de cotización se envían con
Formspree (https://formspree.io/f/mvkrpyyg) y llegan al correo de la cuenta de Formspree.

## Ver en tu computador
Doble clic en `index.html`.

## Publicar en Render como sitio estático (gratis, no se "duerme")
1. Sube esta carpeta a GitHub (nuevo repositorio `imci_estatico` en GitHub Desktop).
2. En render.com: New → **Static Site** → elige `imci_estatico`.
   - Build Command: dejar vacío
   - Publish Directory: `.`
3. Create Static Site. Te da un enlace tipo `https://imci-estatico.onrender.com`.

## Cambiar algo
- Textos: abre el `.html` en VS Code, cambia el texto y guarda.
- Fotos: reemplaza el archivo en `assets/img/fotos/` con el mismo nombre.
- Luego en GitHub Desktop: Commit to main → Push origin.
