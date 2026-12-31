# Jim Harker Portfolio

A single-page portfolio site. No build step, no dependencies — just static files.

## Files

- `index.html` — The complete site. CSS, JavaScript, and the hero image are all embedded in this one file.
- `DESIGN_SYSTEM.md` — The visual design system the site follows (colors, type, layout, components).
- `.nojekyll` — Tells GitHub Pages to serve the files as-is.

## View locally

Double-click `index.html`, or open it in any modern browser.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example `portfolio`, or `<your-username>.github.io` for a root URL).
2. Upload these files to the root of the repo (Add file → Upload files, then Commit).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
5. After a minute or two, the site is live at `https://<your-username>.github.io/<repo-name>/`.

## External dependency

Nunito Sans loads from Google Fonts. If it can't load, the page falls back to Arial, then the system sans-serif.
