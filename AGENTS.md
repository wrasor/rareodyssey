## Cursor Cloud specific instructions

This is a minimal static HTML site (GitHub Pages) with no build system, dependencies, or package manager.

**Serving locally:** Run `python3 -m http.server 8080 --directory /workspace` to serve the site on port 8080. Open `http://localhost:8080/` in a browser to view.

**Project structure:**
- `index.html` — The entire site (single static HTML page)
- `CNAME` — Custom domain config for GitHub Pages (`rareodyssey.com`)

**No lint, test, or build steps exist.** There are no dependencies to install. Validation is limited to opening the HTML in a browser and confirming it renders correctly.
