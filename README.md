# Atelier — Capstone E-Commerce Catalog

A modular, client-side-routed product catalog built with vanilla ES
modules — no framework, no bundler required to run it, though a build
step is included to produce a minified production bundle.

## Architecture

```
src/
  index.html              shell: header mount point + #app-outlet
  css/styles.css           single stylesheet, CSS Grid for page layout,
                            Flexbox for local component alignment
  js/
    main.js                entry point — registers routes, mounts navbar
    router.js               minimal hash router (works on any static host,
                            zero server rewrite config needed)
    state.js                cart state + localStorage persistence
    data.js                  product catalog (mock data layer)
    components/
      navbar.js              persistent nav, subscribes to cart state
      productCard.js          reusable card, returns a DOM node
    views/
      home.js                catalog grid + category filter
      product.js              product detail + add-to-cart
      cart.js                  cart table, quantity edit, checkout stub
dist/                      production build output (generated)
build.js                   minification script (terser, clean-css, html-minifier-terser)
netlify.toml / vercel.json deploy configs, both point at dist/
```

**Routing:** hash-based (`#/`, `#/product/p1`, `#/cart`). This is a
deliberate choice for static hosting — the server only ever serves
`index.html`, so no platform-specific rewrite rule is required for the
catalog, product detail, and cart routes to all resolve correctly,
including on a hard refresh.

**State:** the cart lives in `state.js` as the single source of truth.
Every read/write goes through `getCart()` / `addToCart()` /
`setQuantity()` / `removeFromCart()` / `clearCart()`, and every write
persists to `localStorage` and notifies subscribers (`onCartChange`),
so the navbar badge and cart view stay in sync without manual DOM
hunting.

## Run locally

No build needed for development — it's plain ES modules:

```bash
cd src
python3 -m http.server 8000
# open http://localhost:8000
```

## Production build (asset optimization)

```bash
npm install
npm run build       # writes minified output to dist/
```

This minifies and mangles all JS modules with terser, minifies the
stylesheet with clean-css, and minifies/inlines-where-safe the HTML
shell with html-minifier-terser. On this build, JS shrank ~29% and CSS
~16% with no behavior change — verify with `python3 -m http.server`
from inside `dist/` before deploying.

## Deploy

### Netlify (recommended — zero CLI needed)
1. Push this folder to a GitHub repo (or use Netlify's drag-and-drop).
2. **Drag-and-drop path:** go to https://app.netlify.com/drop and drag
   the `dist/` folder in directly — you get a live URL in seconds.
3. **Git path:** "Add new site" → "Import an existing project" → pick
   the repo. `netlify.toml` already sets `publish = "dist"`, so no
   manual config is needed. Set the build command to
   `npm install && npm run build` if you want Netlify to run the build
   itself rather than committing `dist/`.

### Vercel
1. `npm install -g vercel` (or use the dashboard import flow).
2. From the project root: `vercel --prod`.
3. `vercel.json` already points `outputDirectory` at `dist/` with an
   empty `buildCommand` — if you want Vercel to build, set
   `"buildCommand": "npm install && npm run build"` instead, or run
   `npm run build` locally first and deploy the static `dist/` folder.

### Render (static site)
1. New → Static Site → connect the repo.
2. Build command: `npm install && npm run build`
3. Publish directory: `dist`

Any of the three gives a public HTTPS URL with the live app.
