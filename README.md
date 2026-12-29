# Mis XV Años — Anandha Georyet

Invitación digital interactiva construida con Astro, Tailwind CSS y optimización automática de imágenes (`avif` / `webp`).

## Desarrollo local

```bash
pnpm install
pnpm dev
```

## Compilación de producción

```bash
pnpm build
pnpm preview
```

## Despliegue en Vercel

El proyecto está listo para desplegarse como sitio estático (`output: 'static'`) en Vercel usando `pnpm` y Node `22.x`.

- **Vista previa de WhatsApp (`og:image`)**: `astro.config.mjs` toma automáticamente `VERCEL_PROJECT_PRODUCTION_URL` (o `SITE_URL` si defines un dominio personalizado en variables de entorno) para generar URLs absolutas en `og:image` y `og:url`.
- **Música de fondo**: ubicada en `public/audio/tiempodevals.m4a`.
