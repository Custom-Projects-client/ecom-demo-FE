# Swarnika (frontend)

Customer website for the Swarnika demo jewellery store — React 18, TypeScript, Vite, Tailwind CSS, Redux Toolkit and React Router.
All data comes from the Swarnika API (separate backend repository).

## How it talks to the API

The app always calls a **relative** `/api` (and `/media` for images). The host forwards those paths to the API, so the browser sees a
single origin — required for the httpOnly login cookie.

| Where | Forwarding |
|---|---|
| Local dev | Vite proxy → `http://localhost:4000` (override with `VITE_API_PROXY_TARGET`) |
| Vercel | `vercel.json` rewrites → `https://ecommerce-demo-srlo.onrender.com` |
| Netlify | `netlify.toml` redirects → `https://ecommerce-demo-srlo.onrender.com` |
| Docker | `nginx.conf` proxies → `http://api:4000` |

**If your API URL differs**, change it in `vercel.json` (or `netlify.toml`), commit and push.

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173 — needs the API running on :4000
```

| Command | What it does |
|---|---|
| `npm run dev` | Dev server with API proxy |
| `npm run build` | Typecheck + production build to `dist/` |
| `npm run preview` | Serve the build locally |
| `npm test` | Unit tests |

## Deploy on Vercel (free)

Vercel → **Add New → Project** → import this repo → **Deploy**. No settings or environment variables needed; `vercel.json` sets the
build, output, API rewrites and SPA fallback. Deploy the API first, or the site will show "We could not reach the server".

## Design

Design tokens, components, responsive rules and the banner/focal-point rules: [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md).

Demo login: `priya.sharma@example.com` / `Swarnika@123`.
