# Warm Film Pack — Landing Page

Mobile-first landing page for **Warm Film Pack - 10 Lightroom Presets** (`$19` launch price, `$25` regular price).

## Structure

- `index.html` — Self-contained landing page with inline CSS and JS
- `assets/` — Landscape and still-life example photos used in the interactive before/after comparison and sample cards (no real faces)
- `presets/` — Directory where your real sample zip archive should be placed

## Placeholders to Replace Before Launch

1. **Free sample archive (`.zip`)**
   - The three sample download buttons (`01-Warm-Film`, `02-Portra-Soft`, `03-Golden-Hour`) are wired to:
     `presets/warm-film-sample-3-presets.zip`
   - Because the actual `.xmp` and `.dng` preset files were not in this workspace, that zip file is **not included**. Upload your real zip to `warm-film-pack/presets/warm-film-sample-3-presets.zip` to enable downloads.

2. **Gumroad checkout link**
   - The `$19` purchase button (`#gumroad-buy-btn`) in `index.html` currently uses a placeholder URL:
     `https://YOUR-USERNAME.gumroad.com/l/warm-film-pack`
   - Replace it with your live Gumroad product URL before publishing.

## Local Preview

```bash
python3 -m http.server 8080 --directory /home/antigravity/warm-film-pack
```

Then open `http://localhost:8080`.
