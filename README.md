# Carta digital de Bananas.pe

## Publicar gratis en GitHub Pages
1. Crea una cuenta en github.com y un repositorio **público** (por ejemplo `carta`).
2. En el repositorio: **Add file → Upload files**. Descomprime el ZIP y arrastra **todo el contenido**
   (index.html, la carpeta img, la carpeta fonts, el PDF). `index.html` debe quedar en la raíz.
3. **Commit changes**.
4. **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
5. En unos minutos la carta estará en `https://USUARIO.github.io/REPOSITORIO/`.

## Vista previa en WhatsApp (hazlo antes de compartir)
En `index.html` busca `https://USUARIO.github.io/REPOSITORIO/` (aparece 2 veces) y cámbialo
por tu dirección real. Así el enlace mostrará logo y fotos al enviarlo.

## Cambiar un precio
Edita `index.html` en GitHub (ícono del lápiz), busca el nombre del plato y cambia el número.
El PDF no se actualiza solo: hay que generarlo de nuevo.

El archivo `.nojekyll` es opcional; si no se sube (está oculto), la web funciona igual.
