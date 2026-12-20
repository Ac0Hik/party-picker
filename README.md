# Party picker

A party toolkit for phones: multi-touch finger chooser (pick, teams, turn order), coin flip, name wheel, random numbers and dice, and party games. One static HTML file, no backend, works offline once installed.

See [prototype/SPEC.md](prototype/SPEC.md) for the full specification. `prototype/index.html` is the original example the app started from.

## Install on your phone

- **iPhone:** open the site in Safari → Share → **Add to Home Screen**.
- **Android:** open the site in Chrome → ⋮ menu → **Install app**.

## Releasing an update

Bump the version in **both** places so installed apps pick up the change (the deploy workflow fails if they differ):

1. `VERSION` in `sw.js` (e.g. `pp-v1.0.1`)
2. The footer text in `index.html` (e.g. `v1.0.1`)

## Credits

Developed by ac0hik and Claude.

## Deployment

Every push to `main` deploys through GitHub Actions (`.github/workflows/deploy.yml`). Only the app files are published: `index.html`, `manifest.webmanifest`, `sw.js` and `icons/`. One-time setup: **Settings → Pages → Source: GitHub Actions**.
