# Pro Debate Banner Studio

Interactive browser-based banner and poster editor (no build step or backend required). Ready to deploy directly on **GitHub Pages**.

## Files
- `index.html` — Full editor app (templates, fonts, 360° shadow dial, clipping masks, drag/group/lock, undo/redo, auto-save, pixel-perfect PNG export).
- `assets/salah.jpg` — Left speaker image.
- `assets/ephrem.jpg` — Right speaker image.

## How to Deploy on GitHub Pages
1. Create a new repository on GitHub (for example, `debate-banner-studio`).
2. Upload `index.html`, `README.md`, and the `assets/` folder to the repository.
3. Go to **Settings** → **Pages**.
4. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
5. After ~1 minute, your live editor will be available at:
   `https://<your-username>.github.io/<repo-name>/`

## Features
- 4 standard poster templates & 8+ custom background gradients / background image upload
- 8 aspect ratios (`9:16`, `4:5`, `3:4`, `2:3`, `1:1`, `4:3`, `16:9`, `3:1`)
- Amharic & English Google Fonts + per-letter/word styling (bold, color, highlight box, shadow)
- Title Overlap / Intersect dual-layer system
- Free drag (`Single`), `Group` move, and `Lock All` modes
- Adjustable speaker cards & Illustrator clipping masks (circle, rounded, hexagon, arch, half-cut, pop-out)
- 360° interactive shadow compass dial
- Auto-Save (`localStorage`), Undo/Redo (`Ctrl+Z` / `Ctrl+Y`), and JSON project export/import
- Pixel-perfect HD PNG export powered by `html-to-image`
