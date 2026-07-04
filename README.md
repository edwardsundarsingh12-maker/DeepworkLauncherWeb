# DeepWork Launcher — Website

Marketing site for **DeepWork Launcher** (Android minimal focus launcher).
Static, no build step: `index.html`, `whats-new.html`, `privacy.html`, `terms.html` + shared `styles.css` / `app.js`.

## Preview locally

```bash
cd DeepworkLauncherWeb
python -m http.server 8080
# open http://localhost:8080
```

## Assets

- `assets/app-1.png … app-8.png` — phone-screen crops used in the hero mockups and carousel.
- `assets/screenshot-1.png … screenshot-8.png` — full ASO images (with headlines); `screenshot-1.png` is the og:image.
- `assets/icon.svg` — generated brand icon (gold `›` prompt + purple cursor). Replace with a real
  app-icon export if preferred (512×512; keep the filename or update references).
- `assets/badge-googleplay.svg` — generated, trademark-safe Play badge.

## Things to swap before launch

- **Google Play URL** — currently the placeholder
  `https://play.google.com/store/apps/details?id=com.deepwork.launcher` (in all 4 pages: nav Download
  button, hero badge, CTA band, footer). Replace once the app is published.
- **Release dates/notes** in `whats-new.html` when you ship new versions — copy an existing
  `<article class="release">` block.

## Deploy to GitHub Pages

1. Create a repo and push this folder's contents to the root of `main`.
2. Repo → Settings → Pages → Source: **GitHub Actions**.
3. `.github/workflows/pages.yml` deploys automatically on every push to `main`.

## Theme

Dark only. Golden `#E9CF73` primary (from the app icon) + royal purple `#8B5CF6` accent — matching
the app's "Premium Golden" and "Royal Purple" themes. All tokens live in `:root` in `styles.css`
for easy retheming.

Contact: edwardsundarsingh12@gmail.com
