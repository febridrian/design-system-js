# Jobseeker Design · v2

Documentation site for **Jobseeker Design (JDS)**, the design system for every Jobseeker product: tokens, 150 React components, patterns, product themes and resources.

The whole site is one static file, `index.html` (about 7.7 MB). It needs no build step and no server code.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Publish with GitHub Pages

This repository already contains the workflow `.github/workflows/pages.yml`.

1. Push the repository to GitHub (branch `main`).
2. In the repository go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The workflow deploys on every push to `main`. The address appears in **Actions** and in **Settings → Pages**, usually `https://<user>.github.io/<repository>/`.

## What it loads from the internet

| Resource | Source |
|---|---|
| React 18.3.1 and ReactDOM | cdnjs.cloudflare.com |
| Plus Jakarta Sans and JetBrains Mono | Google Fonts |

Everything else (tokens, component bundle, previews, 1,172 icons in four styles, flags, product logos) is embedded in `index.html`.

## Links

Pages use hash links, so they work on any host without server configuration, for example `#components`, `#c-Button`, `#colors` or `#icon-bell-01`.

## Source

The site is generated from the Propel design system artifact (namespace `window.Jobseeker`). To update it, regenerate `index.html` from Propel and push the new file.
