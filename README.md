# Caryooo website

One-page marketing site for Caryooo, the plain-English car-care app for UK drivers.

Static HTML and CSS only. No build step, no JavaScript, no external requests (fonts are self-hosted).

## Publish with GitHub Pages

1. Push this folder's contents to the root of your repo's `main` branch.
2. In the repo go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

All asset paths are relative, so it works under a project path as well as on a custom domain. `.nojekyll` is included so Pages serves the files as they are.

## Preview locally

    python3 -m http.server 8000

then open http://localhost:8000.

## Files

- `index.html`: the whole page
- `assets/`: logo, favicon and Nunito font files
