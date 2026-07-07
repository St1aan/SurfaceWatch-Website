# SurfaceWatch — Marketing Site

Single-page static site for [SurfaceWatch](../Code), built for GitHub Pages. No build step — plain HTML/CSS/JS.

## Publish to GitHub Pages

1. Push this directory to a GitHub repository (as the repo root, or as a `docs/` folder).
2. In the repo: **Settings → Pages → Source: Deploy from a branch**, pick the branch and folder (`/` root or `/docs`).
3. The site goes live at `https://<user>.github.io/<repo>/`.

`.nojekyll` is included so GitHub serves the files as-is.

## Preview locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```
