# SiteLogic Systems website

The site at **sitelogicbuilds.com**.

- `public/` — everything that goes online: the page (`index.html`), project promo videos, posters and icons.
- `wrangler.jsonc` — Cloudflare settings. The Worker named here serves the `public/` folder.

Every push to `main` is built and published by Cloudflare Workers Builds.
