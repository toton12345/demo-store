# VELOR — Premium 3D Tech Storefront (Demo)

A premium demo e-commerce site for trending US tech products, with live, interactive 3D product views and motion graphics.

**Live demo:** https://toton12345.github.io/demo-store/

## Features
- Six real-time 3D products built in Three.js (no model files needed): headphones, smartwatch, earbuds, smart ring, VR headset, smart speaker
- 3D viewer: drag to rotate, scroll or pinch to zoom, live color/finish switching
- Scroll-driven 3D showcase with color morphing
- Motion: animated loader, kinetic headline, word-split reveals, magnetic buttons, card tilt, spotlight hover, marquees, fly-to-cart, confetti
- Working cart drawer: quantities, saved in the browser (localStorage), free-shipping progress bar, simulated checkout
- Product filters, holiday countdown, reviews marquee, newsletter form
- Responsive (mobile, tablet, desktop), respects `prefers-reduced-motion`, and falls back to images if a device has no WebGL
- Static site: no build step. Deploys straight to GitHub Pages.

## Folder structure
```
index.html
css/style.css
js/main.js
README.md
.nojekyll
.gitignore
```

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
(Opening `index.html` directly from disk will not load the ES modules; use a local server.)

## Deploy to GitHub Pages
1. Upload all files and the `css` and `js` folders to a public GitHub repo (e.g. `demo-store`).
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** → Save.
3. The site goes live at `https://<username>.github.io/<repo>/` in about a minute.

## Customizing
- Products, prices, colors and specs: the `PRODUCTS` list at the top of `js/main.js`
- Reviews: the `REVIEWS` list in `js/main.js`
- Colors and fonts: the `:root` variables at the top of `css/style.css`

## Tech
HTML, CSS, vanilla JavaScript (ES modules), [Three.js](https://threejs.org) r160 loaded from the jsDelivr CDN.

> VELOR is a fictional brand. This is a demo storefront: no real orders or payments are processed. Customer counts, ratings and reviews are placeholder content; replace them with real data before using this for a live store.
