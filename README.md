# PALMFROND — The Coastal Market

An interactive low-poly coastal retail concept built with Blender 5.3, Rust Blender MCP 0.5.5 and Three.js.

## Run locally

From this directory:

```bash
python3 -m http.server 8765
```

Open <http://localhost:8765>.

## Experience

- Explore the U-shaped coastal market and five concept stores.
- Orbit, pan and zoom around the 3D world; select objects for closer inspection.
- Switch between the boutiques, coconut bar and overview camera positions.
- Adjust sheer garment opacity and choose seafoam, sunset or linen fabric colours.
- Toggle day/night and clear, mist or tropical-shower weather.
- Responsive desktop and mobile layout.

## Source assets

- `assets/palmfrond.glb` — Blender scene export for the web.
- `index.html` — single-file Three.js experience; Three.js modules load from jsDelivr CDN.
- The editable Blender project is kept separately at `../beach-mall.blend`.

## Deployment

The site is static and can be hosted on GitHub Pages. The deployment workflow publishes the repository root on pushes to `main`.
