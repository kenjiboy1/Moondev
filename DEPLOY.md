# MoonDev Hosting & Discord OAuth

## 1. Environment variables (`.env` / Hosting Secrets)

Stel deze variabelen in op je hostingplatform (nooit in frontend-code zetten):

- `DISCORD_CLIENT_ID` — `1546620903151116348`
- `DISCORD_CLIENT_SECRET` — Te vinden in het Discord Developer Portal onder **OAuth2 > Client Secret**
- `APP_URL` — De exacte publieke URL van je website (zonder slash op het eind, bijv. `https://jouwdomein.nl`)
- `OWNER_DISCORD_IDS` — `1356676535674998957,1558440311221649411` (standaard al toegestaan)

Voeg in het Discord Developer Portal bij **OAuth2 > Redirects** altijd exact deze URL toe:
`https://JOUW-DOMEIN/auth/callback`

## 2. Full-stack hosting (aanbevolen voor Discord login + product uploads)

Omdat Discord OAuth een server-side `CLIENT_SECRET` en productopslag (`data/products.json` & `data/uploads/`) gebruikt, draai je de website op een Node.js hosting zoals **Railway**, **Render**, **Fly.io**, **VPS** of **Cloud Run** (eventueel met Cloudflare DNS/Proxy ervoor):

```bash
npm install
npm run build
NODE_ENV=production PORT=3000 npx tsx server.ts
```

Zorg bij Railway/Render/Fly/VPS voor een **persistent volume** op `/app/data` zodat geüploade foto's en toegevoegde producten behouden blijven bij herstarts.

## 3. Cloudflare Pages (alleen frontend / statische hosting)

Wil je alleen de statische website hosten op Cloudflare Pages?
- **Build command:** `npm run build`
- **Build output directory:** `dist`
- `wrangler.toml` en `public/_redirects` staan al klaar in de repository.

> Let op: op puur statische Cloudflare Pages werkt geen Express-backend (`server.ts`), dus voor Discord login en het toevoegen/opslaan van producten kun je het beste een Node.js host met Cloudflare-proxy gebruiken (of de API-routes later omzetten naar Cloudflare Workers + R2/D1).
