# rust-gdb Reference

[Open the reference](https://scristobal.github.io/gdb-rust-ref-web/)

Search GDB commands, copy examples, or step through a Rust program. Press `/` to search and `?` for keyboard shortcuts.

## Local use

Open `index.html` in a browser. The styles, scripts, artwork, and fonts are embedded, so the reference works offline.

## Publishing

GitHub Pages publishes the repository root over HTTPS whenever you push to `main`. The empty `.nojekyll` file tells Pages to serve the static files directly.

After committing changes to `index.html`, publish them with the following command.

```sh
git push origin main
```
