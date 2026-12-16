# AutoDash 3D Car Models Catalog

Public CDN repository for AutoDash Headunit Launcher 3D car model PNGs.

## Structure
- `catalog.json` — Master list of brands & models loaded by AutoDash over HTTPS.
- `cars/<brand>/<id>.png` — Transparent side-profile 3D car PNGs organized by brand slug (recommended: 960px wide, facing right, 16px L/R margin, 4px top margin, 0px bottom margin, no background/shadow).

## First-Time Publish to GitHub
1. Create a **Public** repository on GitHub named `autodash-car-models` under `unknown0091`.
2. Push this folder:
   ```powershell
   cd car-models
   git init -b main
   git add .
   git commit -m "Initial AutoDash 3D car models catalog"
   git remote add origin https://github.com/unknown0091/autodash-car-models.git
   git push -u origin main
   ```

## Adding New Car Models (No App Update Required!)
1. Drop your transparent PNG into `cars/<brand>/<id>.png` (e.g., `cars/toyota/toyota_corolla.png`).
2. Add or verify its entry in `catalog.json`:
   ```json
   { "id": "toyota_corolla", "brand": "Toyota", "name": "Corolla", "url": "toyota/toyota_corolla.png" }
   ```
3. Commit and push to `main` — all AutoDash users automatically see and can download it!
