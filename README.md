# Sazid Khan — Portfolio

A dependency-free, responsive personal portfolio built as a static HTML/CSS/JavaScript site.

## Local preview

Open `index.html` directly, or serve the repository root:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Production build

The Cloudflare build emits only public website assets into `dist/`:

```bash
npm run build
```

## Cloudflare Pages

Recommended deployment model: **Cloudflare Pages + GitHub integration**.

Use these build settings in Cloudflare Pages:

- Production branch: `main`
- Framework preset: `None`
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: repository root / blank

Wrangler commands are also available:

```bash
npm run cf:whoami
npm run cf:projects
npm run cf:deploy
npm run cf:deploy:preview
```

`cf:deploy` deploys the built `dist/` directory to the Pages project named `sazid-portfolio`.

## Structure

- `index.html` — semantic single-page portfolio
- `styles.css` — editorial grid, responsive design and visual system
- `script.js` — mobile navigation, sticky header state and reveal animation
- `_headers` — Cloudflare security and cache headers
- `scripts/build.mjs` — deterministic static production build

## Before final launch

Replace placeholder email / profile / case-study links with the final URLs.
