# nova-privacy

Public website for the Nova Homepage browser extension, served by GitHub Pages from the `main` branch: the landing page (`index.html`), the privacy policy (`privacy.html`), the Hebrew landing page (`he/index.html`), and the project README. The extension's source code is not in this repository.

<!-- BEGIN core-rules v2 (generated from the shared core-rules.md; do not edit by hand) -->

## Core rules (apply to every agent)

- Read this file first. If `HANDOFF.local.md` or `NOTES.local.md` exist next to it, read them too (local only, not in git).
- Never push, force-push or create remotes unless the owner explicitly asks. Work on a branch named `agent/<tool>-<topic>`; merge to `main` only through a pull request.
- Never commit or print secrets (`.env`, keys, tokens). Keep personal paths, emails and private repo names out of tracked files.
- Package managers: JavaScript uses the one the repo's lockfile shows (`npm` for `package-lock.json`, otherwise `pnpm`), Python uses `uv`. Do not switch without being asked.
- Dev servers listen on `127.0.0.1` only, unless the owner asks otherwise.
- Do not delete or overwrite user data. Move it to an archive folder or ask first, and do a dry run before bulk changes.
- Make the smallest change that solves the task. Run this project's own check and test commands (see Run and Test in this file) and say what you ran and what you could not verify.
- If you have no access to the repository (a chat-only agent), return a unified diff or complete files, and list what the owner should verify.

<!-- END core-rules -->

## Layout

- `index.html`, `privacy.html` - English pages. `he/index.html` - Hebrew landing page.
- `assets/` - stylesheet, script, fonts, icons, Open Graph image, screenshots (`shots/`) and release banners.
- `README.md`, `README.he.md`, `ROADMAP.md`, `SECURITY.md` - repository documents. `LICENSE` - MIT.
- `.github/FUNDING.yml` - sponsor links.

## Rules for this repository

- It is public: English only in code and docs (the Hebrew pages are content), no local paths, no personal names or emails, no private repository names.
- The privacy policy is a public commitment. Change it only together with the matching extension release, and keep the English and Hebrew landing pages in step.
- Publishing happens on merge to `main` (GitHub Pages). Merging is a deploy.

## Run / Test

- No tests and no build step: the site is static HTML, CSS and JavaScript.
- Preview locally with any static server bound to `127.0.0.1`, for example `uv run python -m http.server 8000 --bind 127.0.0.1`, then open `http://127.0.0.1:8000/`.
- Before a merge, open both languages of each page and check that links, images and the language switch work.
