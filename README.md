# nachodallago.com

Web personal de **Nacho Dal Lago — Ingeniero en Inteligencia Artificial**.
Automatizaciones con IA · workflows con n8n · servidores conectados vía MCP.

## Stack

- **[Astro 7](https://astro.build)**: sitio 100% estático, HTML pre-renderizado y casi cero JavaScript.
- **[Tailwind CSS 4](https://tailwindcss.com)** vía `@tailwindcss/vite`, con el CSS crítico inline.
- **Geist Variable** self-hosted (sin requests a Google Fonts).
- Plataforma web moderna en lugar de librerías: Popover API (menú mobile), `<details name>` (FAQ),
  Scroll-Driven Animations (revelado al scrollear) y `@starting-style`, todo sin JS.
- SEO: JSON-LD (`Person`, `ProfessionalService`, `FAQPage`), Open Graph, sitemap, `robots.txt` y `llms.txt`.
- Build en ~1-2 s. Imagen Docker final: nginx alpine con assets pre-comprimidos con gzip.

## Desarrollo

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # genera ./dist
npm run preview
npm run check    # type-check
```

Requiere Node `>=22.12`.

El contenido (servicios, métricas, FAQ, timeline, links) vive en `src/data/site.ts`.

## Deploy en Dokploy

1. **Create Application** → conectar este repositorio (branch `main`).
2. **Build Type**: `Dockerfile` (path `./Dockerfile`, context `.`).
3. **Domains**: agregar `nachodallago.com` (y `www.nachodallago.com`, que redirige 301 al apex), **container port `80`**, HTTPS con Let's Encrypt.
4. **Deploy**. Opcional: activar *Auto Deploy* para desplegar en cada push.

El contenedor expone `/healthz` para el healthcheck.

### Resultados de FC 26 (`/fc26`)

La página `/fc26` guarda los partidos en **SQLite** a través de una API chica en Node
(`server/fc26-api.mjs`, sin dependencias: usa `node:sqlite`). En el contenedor corren nginx
(sitio estático + proxy de `/api/fc26/`) y la API en `127.0.0.1:8787`.

En Dokploy:

- **Environment**: `FC26_PIN=<pin>`. Se pide al entrar a `/fc26` (ver, cargar, borrar, fotos y partidos en vivo); después queda una sesión en una cookie por un año. Cambiar el PIN cierra todas las sesiones. Sin PIN configurado, la API es pública y de solo lectura.
- **Advanced → Volumes**: montar un volumen en `/app/data` (ahí vive `fc26.sqlite`). Sin volumen, la base se pierde en cada deploy.

En local: `npm run api` (con `FC26_PIN=1234` para poder escribir) y `npm run dev` en otra terminal.

Probarlo en local:

```bash
docker build -t nachodallago .
docker run --rm -p 8080:80 -e FC26_PIN=1234 -v fc26-data:/app/data nachodallago   # http://localhost:8080
```

### Presentación para los que llegan desde Instagram

Si la visita viene del link de la bio de Instagram (Instagram le agrega `utm_content=link_in_bio`,
o el referrer / el navegador interno de la app es Instagram), la home muestra primero una presentación
animada tipo historia ("Te vi.", "Viniste a chusmear.", …) con dos contadores: cuántas veces stalkearon la web desde Instagram (total,
en la tabla `counters` de la misma SQLite vía `POST /api/stalk`) y cuántas veces lo hizo esa persona
(en su navegador). Aparece una vez por pestaña. Para verla sin sumar al contador: `/?ig`.
Componente: `src/components/vi/IgGate.astro`. Funciona con el HTML cacheado en Cloudflare (la detección
es del lado del cliente) y el script lleva `data-cfasync="false"` para que Rocket Loader no lo demore.

Debajo del aviso legal hay una marquesina en letra chica con el ranking de stalkeos por localidad
(`Córdoba 12 · Villa Allende 4 · …`, tabla `stalk_places`). La localidad la deduce Cloudflare de la IP:
hay que activar en Cloudflare **Managed Transforms → Add visitor location headers**. Solo se guarda el
conteo por ciudad, nada de cada visita; sin datos, la marquesina no se muestra. Componente: `src/components/vi/StalkMarquee.astro`.

Las URLs del sitio anterior (`/projects`, `/blog`, `/shop`, `/gaming`, `/contact`, …) redirigen con 301 a la nueva home.

## Legacy

El sitio anterior (PHP + jQuery + Bootstrap) está archivado en [`Legacy/`](./Legacy). No se incluye en el build ni en la imagen Docker.
