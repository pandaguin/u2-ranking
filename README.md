# U2 / Ranked

A static, browser-local U2 album ranking tool. Publish `dist/` using the existing project in `.openai/hosting.json`.

## GitHub Pages

Public website: https://pandaguin.github.io/u2-ranking/

The GitHub Pages workflow publishes `dist/` automatically when it or the workflow changes on `main`. It can also be run manually from the repository's Actions tab. No installation or build is required.

## Run locally

```sh
python3 -m http.server 4173 --directory dist
```

Open http://localhost:4173. No installation or build is required. `dist/app.js` contains the curated album metadata and application; `dist/assets/` contains all sixteen 600px covers. The original `U2-Album-Ranking.html` opens the same application via its `dist/` base URL.

Album images and song sequences were retrieved from Apple Music/iTunes, with each album's source URL retained in its metadata and tracklist dialog. Standard album tracklists omit regional bonus tracks; Songs of Surrender uses the complete 40-song edition. Carnaval de Luz was additionally checked against https://www.u2.com/products/carnaval-de-luz-standard-cd.

## Verification — 1 December 2026

- Terminal HTTPS access: successful HTTP 200 response.
- All sixteen local album covers load at 600 × 600; artwork visually inspected.
- All sixteen tracklist dialogs open with the expected song counts (including 40 for Songs of Surrender and 12 for Carnaval de Luz).
- Actual pointer drag: album cover into ranking, and ranked album thumbnail to another position.
- Add, move, remove, clear, duplicate prevention, boundary controls, and ranking persistence after reload checked in the browser.
- PNG files downloaded from a partial ranking (1600 × 820) and complete ranking (1600 × 2140); the full image was visually inspected, including long titles and all sixteen covers.
- Desktop and 390px mobile layout checked, with no horizontal overflow or browser console errors.
- JavaScript syntax checked with `node --check dist/app.js`.
