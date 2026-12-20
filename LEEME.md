# B737 ATA Index: cómo publicarla e instalarla

## Contenido
- `index.html`: la carátula.
- `manifest.webmanifest`: datos de la app (nombre, colores, iconos).
- `sw.js`: service worker (funcionamiento sin conexión e instalación).
- `favicon.ico` e `icons/`: iconos para navegador, Android, iPhone y escritorio.

## Publicar
1. Sube **todo el contenido de esta carpeta** a la raíz de tu web, junto a las páginas `b737ng_fim_ataXX_fault_catalog.html`, `b737ng_wdm_ata91.html` y `b737ng_amm_ata05_access_panels.html`.
2. La web debe servirse por **HTTPS** (GitHub Pages, Netlify, Cloudflare Pages y similares lo dan gratis). Sin HTTPS no se puede instalar.
3. Si tu servidor no reconoce `.webmanifest`, configúralo como `application/manifest+json`.

## Instalar (usuario final)
- **Android / Chrome / Edge:** menú ⋮ → "Instalar aplicación" (o el icono de instalar en la barra de direcciones).
- **iPhone / iPad (Safari):** botón Compartir → "Añadir a pantalla de inicio".

## Actualizar
Cada vez que publiques cambios, sube el número de `CACHE_VERSION` en `sw.js` (por ejemplo `b737-ata-v2`) para que los dispositivos limpien la caché antigua.
