# rust-gdb Reference

[Open the reference](https://scristobal.github.io/gdb-rust-ref-web/)

Search GDB commands, copy examples, or step through a Rust program. Press `/` to search and `?` for keyboard shortcuts.

## Local use

Open `index.html` in a browser. The styles, scripts, artwork, and fonts are embedded, so the reference works offline.

## Publishing

GitHub Pages serves the root of the `gh-pages` branch over HTTPS. The empty `.nojekyll` file tells Pages to serve the static files directly.

After committing changes to `index.html` on `main`, push the same commit to both branches to publish it.

```sh
git push origin main main:gh-pages
```
