# GeoRef — single-file browser georeferencer

A zero-install, in-browser georeferencer inspired by ArcGIS / QGIS Georeferencer.
Open **`georef4.html`** locally or host it on GitHub Pages.

## Features

- **Dual-pane UI** — image on the left, Leaflet map on the right, like QGIS.
- **Transform ladder** with QGIS-style selection:
  - Translation (1+ GCPs)
  - Helmert / Similarity (2+ GCPs, closed-form Procrustes in ℂ, with reflection auto-detect for mirror-flipped scans)
  - Affine (3+ GCPs, least squares, with scale-aware near-collinear guard) — default
  - Projective / Homography (4+ GCPs, **Hartley-normalized DLT** for numerical stability)
- **Model diagnostics** — Helmert and Affine fits expose rotation, scale, shear, and a "reflected" badge so you can sanity-check without reading residuals.
- **All math in EPSG:3857 meters** — no latitude-dependent drift.
- **Residuals panel** with per-point error, total RMS, RMSx, RMSy, σ₀ (a-posteriori sigma of unit weight), redundancy (2n − p), and max error. Worst point gets a pulsing halo so you can find and remove bad ties quickly.
- **Residual vectors** drawn on the map from each GCP to its model-predicted position.
- **Ground-meter estimate** computed per-GCP (`plane_err × cos(lat_i)` for each point, then RMS'd), with an explicit disclaimer that plane-meters ≠ ground-meters in Web Mercator.
- **Fit-to-overlay** and **Fit-to-GCPs** one-click zoom buttons on the map panel.
- **GSD readout** (meters per pixel) on the output raster.
- **Real raster warp** to an offscreen canvas (not just a CSS overlay), so the live preview IS the file you download.
- **Exports** (lazy-loaded where possible):
  - GeoTIFF (`.tif`, EPSG:3857, 8-bit RGBA with unassociated alpha so transparent regions stay transparent instead of flattening to black)
  - PNG/JPEG + world file (`.pgw` / `.jgw`) + `.prj` + ArcGIS `.aux.xml`, zipped
  - QGIS-compatible `.points` (re-openable later)
  - GeoJSON of digitized features with lon-wrap / lat-clamp normalization
- **Digitize mode** — draw polygons, lines, and points on the warped map with Leaflet.draw and export GeoJSON.
- **localStorage autosave** for preferences.

### Performance notes

- Overlay re-renders are coalesced with `requestAnimationFrame` so dragging a GCP doesn't saturate the main thread.
- PNG blobs are generated with `canvas.toBlob` (not `toDataURL`) and served via a single persistent `L.imageOverlay` (`setUrl` / `setBounds`) with blob URLs revoked between updates.
- Projective warp downscales the source to ≤1024 px on the longer axis before per-pixel bilinear inverse-mapping, so multi-megapixel inputs don't blow out memory.
- `geotiff.js` (~250 KB) is lazy-loaded only when the user actually exports a GeoTIFF.

## Usage

1. Drop, paste (Ctrl/Cmd+V), or click **Load Image**.
2. Click **Add GCP**, click a feature on the image, then click the matching spot on the map. Repeat.
3. The bottom workflow bar shows live fit status ("2 more GCPs for Affine" → "Fit: Affine · RMS 3.2 m"). When it's ready the **Snap** button pulses — click it to commit, render the overlay, and zoom to it.
4. Watch the **RMS** in the right panel — the worst point pulses red; disable or drag it until errors look reasonable.
5. Hit **Export → GeoTIFF** (or PNG/JPEG+world file) to download the georeferenced raster. Export **GCPs (.points)** to save your tie points.

### Resume a session

Click **Resume from .points** on the empty image pane — it'll prompt for the original image, then for the saved `.points` file, and place all your GCPs back where they were. Or load the image manually first, then pick **Export → Import GCPs (.points)**. The import validates that the pixel coordinates fall inside the image and warns if it looks like the wrong file.

### Keyboard

| Key                        | Action                          |
| -------------------------- | ------------------------------- |
| `A`                        | Add GCP (click image, then map) |
| `Esc`                      | Cancel current pick             |
| `Ctrl`/`Cmd` + `Z`         | Undo last GCP                   |
| `Del` / `Backspace`        | Delete selected GCP             |
| `Shift` + click img marker | Delete that GCP                 |

## Tips

- Start with **Affine**. Only move to **Projective** if your image is genuinely oblique (a photo of a map on a table, a screenshot of a tilted satellite view). Projective can extrapolate wildly with few or clustered points.
- Distribute GCPs across the whole image, not just one corner.
- Residual > 2×RMS is highlighted. If the "worst" point is an obvious outlier, disable its checkbox rather than forcing the fit through it.

## Deploy to GitHub Pages

```bash
git init && git add . && git commit -m "georef v4"
git remote add origin git@github.com:<you>/<repo>.git
git push -u origin main
# Settings → Pages → Branch: main, folder: / (root)
```

That's it — `https://<you>.github.io/<repo>/georef4.html`.

## Dependencies (all CDN)

- Leaflet 1.9.4 + Leaflet.draw 1.0.4
- geotiff.js 2.1.3 (GeoTIFF write)
- JSZip 3.10.1 (world-file bundle)
- Font Awesome 6.4 + Inter font

## Previous versions

`georef.html`, `georef2.html`, `georef3.html` are earlier prototypes kept for reference.
