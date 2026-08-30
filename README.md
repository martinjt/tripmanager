# Nextleg website

Marketing site for Nextleg, served from Azure Static Web Apps at
<https://getnextleg.com>.

This repository holds the marketing site only. Nextleg itself is a commercial
product and its source is not public.

Copyright Nextleg. All rights reserved.

## Layout

- `site/index.html` — the landing page: hero, features, screens, how it works, pricing
- `site/terms.html`, `site/privacy.html` — the legal pages
- `site/404.html` — not-found page
- `site/styles.css` — all styling, plain CSS on top of the brand tokens
- `site/staticwebapp.config.json` — routing, cache and security headers
- `site/robots.txt`, `site/sitemap.xml`
- `site/assets/brand/` — logos, icons, palette and imagery, copied from `brand/`
  in the app repo
- `site/assets/screens/` — real screenshots of the app

There is no build step. The `site/` directory is uploaded as-is.

## Brand

Everything here follows the Nextleg brand system, which lives in `brand/` in the
app repo — `brand/AGENTS.md` is the operational version and it wins over taste.
The short version:

- Colours come from `assets/brand/palette.css` as `--nl-*` tokens. Never a raw hex.
- **Exactly one Sunrise gradient per page.** It marks the single primary action.
  A second one is a bug. On these pages it is the one filled button.
- Logos are the shipped SVGs. Never redraw the mark or typeset the wordmark.
- Type is Outfit 700 for headings, IBM Plex Sans for body, IBM Plex Mono for
  codes and times.
- Any text over a photo sits on a scrim.
- Voice: a mate who's organised. No corporate travel-desk language.

Assets here are **copies**. If one changes in the app repo, copy it again rather
than editing it in place — they are generated, and a hand-edit will be lost.

## Screenshots

`site/assets/screens/` holds real captures from the mobile app, taken from
`docs/images/mobile-ux/` in the app repo. Re-copy them when the UI changes.

Two of them show placeholder content rather than a bug: trip cover photos fall
back to their region gradient when Unsplash hasn't been reached, and the map on
the trip screen renders without tiles. Retake those two once both are loading if
you want them looking their best.

## Local preview

```bash
python3 -m http.server 8080 --directory site
```

Then open <http://localhost:8080>. Note that `staticwebapp.config.json` does
nothing under this server — the extensionless `/terms` and `/privacy` routes
only work once deployed, so use `/terms.html` locally.

## Deployment

`.github/workflows/swa.yml` deploys `site/` to Azure Static Web Apps on every
push to `main` that touches `site/**`, and on manual dispatch. Pull requests get
their own preview URL, torn down when the PR closes. There is no build step, so
the workflow passes `skip_app_build`.

The Static Web App itself is provisioned by Pulumi in the app repo — the
resource, its custom domain and its DNS all live there. This repo only pushes
content into it, using a deployment token held as the repository secret
`AZURE_STATIC_WEB_APPS_API_TOKEN`.

To mint or replace that token:

```bash
pulumi stack output marketingSwaDeploymentToken --stack martinjt/prod --show-secrets
```

The token is invalidated whenever the Static Web App is recreated, so it has to
be re-copied if that happens.

## Notes

- The legal pages carry `[OPERATOR]` placeholders for the registered entity and
  have not been through legal review. Both need doing before launch.
- The privacy policy is written from what the app actually does, including the
  parts that send data to third parties. If the app's behaviour changes, this
  page has to change with it.
- Pricing is a placeholder section; no plans or prices are published yet.
