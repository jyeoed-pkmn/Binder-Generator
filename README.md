# Binder Generator

Silphfolio's Binder Studio — a single-file, client-side tool for browsing Pokémon
binder page layouts and previewing your own card/art images in them.

## Preview

The whole app lives in [`index.html`](./index.html) — plain HTML/CSS/JS, no
build step and no dependencies. To preview changes:

- **Locally:** open `index.html` directly in a browser, or serve the folder
  (e.g. `python3 -m http.server`) and visit `http://localhost:8000`.
- **Hosted:** enable GitHub Pages for this repo (Settings → Pages → deploy
  from the `main` branch, root folder) to get a live URL that updates on
  every push.

Everything runs in the browser; no images or data are ever uploaded anywhere.
