# Presentations

Slide decks built with [reveal.js](https://revealjs.com/) and written in Markdown, published at <https://www.rkatz.xyz/presentations/>.

How decks must be structured and written is in [`AGENTS.md`](AGENTS.md).

## Decks

| Deck | Source |
| --- | --- |
| coraza-rs: progress report | [`coraza-rs-owasp/`](coraza-rs-owasp/) |
| mod_security, but fancier: um WAF para o OpenShift | [`mod-security-but-fancier/`](mod-security-but-fancier/) |

## Layout

Each deck is one directory with:

- `index.html`: a [reveal.js](https://revealjs.com/) page, loaded from the jsDelivr CDN.
- `slides.md`: the content. `---` starts a new slide, `--` a vertical slide, and `Note:` speaker notes.

## Themes

- `dracula`: the reveal.js theme from the CDN, used by `coraza-rs-owasp`.
- `red`: this repo's theme in [`themes/red.css`](themes/red.css). White slides with red accents and no logo or company name. See the layouts in [`themes/red-example/`](themes/red-example/), served at `/themes/red-example/` on the site, and the details in [`AGENTS.md`](AGENTS.md).

## Preview locally

The page fetches `slides.md`, so it must be served over HTTP; opening the file directly does not work.

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/coraza-rs-owasp/>. Press `S` for speaker notes.

## Add a deck

1. Copy an existing deck directory, for example `cp -r coraza-rs-owasp my-talk`, or `cp -r themes/red-example my-talk` for the `red` theme. For the latter, change `../red.css` to `../themes/red.css` in `my-talk/index.html`.
2. Set the `<title>` in `my-talk/index.html`, and write the slides in `my-talk/slides.md` following [`AGENTS.md`](AGENTS.md).
3. Add the deck to the table above, and push to `main`.

## Publishing

On every push to `main`, [`.github/workflows/static.yml`](.github/workflows/static.yml) builds a root `index.html` that links every `*/index.html` by its `<title>`, then deploys the repository to GitHub Pages. The root `index.html` is generated, so it is ignored by git.

## License

[Apache License 2.0](LICENSE).
