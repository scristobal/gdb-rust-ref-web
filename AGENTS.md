# Maintaining the rust-gdb reference

Keep `README.md` limited to the link and a short introduction for readers.

## Local use

Open `index.html` directly in a browser. No build step is required. Keep styles, scripts, artwork, and fonts embedded so the downloaded page works offline.

## Publishing

GitHub Pages serves the root of `main` over HTTPS. Keep the empty `.nojekyll` file so Pages serves the static files directly.

When publishing, push the commit with `git push origin main`. Verify that the Pages deployment succeeds and that the [live reference](https://scristobal.github.io/gdb-rust-ref-web/) matches the committed `index.html`.
