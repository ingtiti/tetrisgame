# CírculoTris — Despliegue en Cloudflare Pages

Este es un juego estático de un solo archivo (`index.html`), sin build ni dependencias.

## Opción A: Panel de Cloudflare (sin CLI, más fácil)
1. Entra a https://dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets.
2. Arrastra la carpeta completa (o solo `index.html`) y confirma.
3. Cloudflare te da una URL tipo `https://circulotris.pages.dev`.

## Opción B: Wrangler CLI
```bash
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name=circulotris
```

Cada vez que hagas cambios en `index.html`, vuelve a correr el comando `wrangler pages deploy .` para actualizar.
