# TripManager website

Marketing site for TripManager, served from GitHub Pages at
<https://martinjt.github.io/tripmanager/>.

This repository holds the marketing site only. TripManager itself is a
commercial product and its source is not public.

Copyright TripManager. All rights reserved.

## Layout

- `site/index.html` — the whole page; sections are hero, features, screens, how it works, pricing
- `site/styles.css` — all styling, plain CSS with variables at the top
- `site/.nojekyll` — stops GitHub applying Jekyll processing to the artifact

There is no build step. The `site/` directory is uploaded as-is.

## Local preview

```bash
python3 -m http.server 8080 --directory site
```

Then open <http://localhost:8080>.

## Deployment

`.github/workflows/pages.yml` uploads `site/` and deploys it to GitHub Pages on
every push to `main` that touches `site/**`, and on manual dispatch. The Pages
source is set to "GitHub Actions" in the repository settings.

## Notes

- Asset paths are relative, so the site works under the `/tripmanager/` path
  prefix without extra configuration.
- The app screenshots are inline SVG illustrations, not real captures. Replace
  them with real screenshots when the UI settles.
- No custom domain is configured.
- Pricing is a placeholder section; no plans or prices are published yet.
