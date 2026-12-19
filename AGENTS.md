# nova-privacy

Public website for the Nova Homepage browser extension, served by GitHub Pages from the `main` branch: the landing page (`index.html`), the privacy policy (`privacy.html`), the Hebrew landing page (`he/index.html`), and the project README. The extension's source code is not in this repository.

## Layout

- `index.html`, `privacy.html` - English pages. `he/index.html` - Hebrew landing page.
- `assets/` - stylesheet, script, fonts, icons, Open Graph image, screenshots (`shots/`) and release banners.
- `README.md`, `README.he.md`, `ROADMAP.md`, `SECURITY.md` - repository documents.
- `.github/FUNDING.yml` - sponsor links.

## Rules for this repository

- It is public: English only in code and docs (the Hebrew pages are content), no local paths, no personal names or emails, no private repository names.
- The privacy policy is a public commitment. Change it only together with the matching extension release, and keep the English and Hebrew landing pages in step.
- Publishing happens on merge to `main` (GitHub Pages). Merging is a deploy.

## Run / Test

- No tests and no build step: the site is static HTML, CSS and JavaScript.
- Preview locally with any static server bound to `127.0.0.1`, for example `python -m http.server 8000 --bind 127.0.0.1`, then open `http://127.0.0.1:8000/`.
- Before a merge, open both languages of each page and check that links, images and the language switch work.
