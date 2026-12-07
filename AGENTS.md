# Repository guidance

Every presentation here is a [reveal.js](https://revealjs.com/) deck, written in Markdown and served as a static page on GitHub Pages. There is no build step and no local dependency: reveal.js loads from the jsDelivr CDN.

## Deck layout

One directory per deck, named in kebab-case (for example `coraza-rs-owasp/`), with exactly two files:

- `index.html`: the reveal.js shell. It holds no slide content.
- `slides.md`: all the content, loaded by the reveal.js Markdown plugin.

To start a new deck, copy an existing deck directory and change only the `<title>` in `index.html`. For the `red` theme, copy `themes/red-example/` instead and also change its theme link from `../red.css` to `../themes/red.css`. The publish workflow lists the deck on the root page by that `<title>`, so make it the talk's name.

## `index.html` conventions

Keep these the same across decks, so all of them look and behave alike:

- reveal.js `6.0.2` from `https://cdn.jsdelivr.net/npm/reveal.js@6.0.2/dist/`, with the `monokai` code highlight.
- One theme: `dracula` or `red`. See [Themes](#themes) for what each needs in `index.html`.
- `Reveal.initialize` with `width: 1280`, `height: 720`, `hash: true`, `slideNumber: 'c/t'`, and the plugins `RevealMarkdown`, `RevealHighlight`, `RevealNotes`.
- The single `<section data-markdown="slides.md">` with these separators: `data-separator="^\r?\n---\r?\n$"`, `data-separator-vertical="^\r?\n--\r?\n$"`, `data-separator-notes="^Note:"`.

If you upgrade reveal.js, do it in every deck in the same change.

## Themes

Every deck uses exactly one theme, chosen when the deck is created. Do not mix themes in one deck, and do not switch an existing deck's theme unless asked.

| Theme | Look | Source | Start a deck from |
| --- | --- | --- | --- |
| `dracula` | Near-black background, light text, purple headings | reveal.js built-in theme, from the jsDelivr CDN | `coraza-rs-owasp/` |
| `red` | White slides, near-black text, red accents, one left-aligned grid, no branding | This repo: `themes/red.css` | `themes/red-example/` |

### `dracula`

The reveal.js built-in theme. A `dracula` deck's `index.html`:

- Links `https://cdn.jsdelivr.net/npm/reveal.js@6.0.2/dist/theme/dracula.css`.
- Keeps the reveal.js default `center: true`, so every slide is centered vertically.
- Has a `<style>` block that defines `center` (centered text, for the title and closing slides), `big` (headline number) and `muted` (small context line). Content slides are left-aligned by that block.

### `red`

`themes/red.css` is this repo's theme: white slides, near-black text, red (`#ee0000`) accents, the Red Hat Display / Text / Mono fonts from Google Fonts, and a thin line at the top-left and bottom-left of every slide. Everything aligns to one grid: on every slide the content starts 112 px from the left edge, and on content slides the title always starts at the same height. Bullet and quote marks hang in the margin, so their text lines up with the title.

It carries no logo and no company name: keep it that way. Never add a logo, a company name or a company URL to the theme or to the example deck; the font names are the only exception.

`themes/red-example/` shows every layout; copy it to start a `red` deck, and change its theme link from `../red.css` to `../themes/red.css`. A `red` deck's `index.html` differs from a `dracula` deck's only in that it:

- Links `../themes/red.css` in place of the reveal.js theme, and has no `<style>` block: the theme defines every class.
- Sets `center: false` in `Reveal.initialize`, so content slides start at the top. Slides with class `center` are still centered vertically.

Layouts, set in `slides.md`:

| Slide | How |
| --- | --- |
| Title | `<!-- .slide: class="title center" data-background-color="#ee0000" -->`, then `#` title, `###` subheading, `muted` line. Use `#151515` for a black title or closing slide. |
| Section divider | `<!-- .slide: class="divider center" -->`, then `##` (red, with a short red rule) and an optional `###`. |
| Content | `##` title, an optional `###` right after it (the red subheading), then a paragraph, bullets, a table, code or a quote. All left-aligned. |
| Section label | `<p class="marker">Name</p>`, a small red label. On content slides it sits above the title without moving it; on title and divider slides, put it first and it sits above the heading. |
| Headline number | `<p class="big">3.2×</p>` (red, large), then `<p class="muted">…</p>` for context. |
| Flow | `<div class="flow">` with one `<div>` per box, in order: each box draws the arrow that points to it. Box classes: `accent` (red), `off` (dashed, for something proposed or not built), `back` (its arrow points left), `fragment` (appears on the next step, with its arrow). A `<small>` in a box is a gray second line. Up to about 5 boxes. |
| Quote | `>` with the quote, a blank `>` line, then `> — Name, Role`; the last paragraph is styled as the attribution. |
| Dark slide | `<!-- .slide: data-background-color="#292929" -->`. reveal.js marks dark backgrounds, and the theme switches text to white. |

Bullets are red triangles, tables get a thick header rule and striped rows, and `>` quotes get a large red opening mark. Do not put red text or bullets on a red slide: they disappear.

## `slides.md` syntax

- `---` on its own line, with a blank line before and after, starts a new **horizontal** slide (a new topic).
- `--` on its own line, with a blank line before and after, starts a **vertical** slide (detail under the current topic).
- `Note:` starts the speaker notes for the slide; everything after it, up to the next separator, is notes.
- `<!-- .slide: class="center" -->` as the first line of a slide centers it: with `dracula` it centers the text (content slides are left-aligned by default), with `red` it centers the slide vertically.
- `<p class="big">…</p>` shows a headline number; `<p class="muted">…</p>` adds a small line of context below it.

The blank lines around the separators are required: the separator patterns match only a line on its own, between empty lines.

## Deck structure

1. **Title slide**: the theme's title layout, with `#` for the title, `###` for the subtitle, and a `muted` line with the audience and the month.
2. **Content slides**: one `##` heading per slide that states the point. Each main topic is a horizontal slide; its supporting detail goes in vertical slides below it.
3. **Closing slide**: the theme's title layout, `Thank you`, and a link to the project.

## Content rules

- **The slide carries the point, the notes carry the detail.** A slide has a heading plus at most about 4 short bullets, or one table, one code block, or one headline number. Bold only the key words.
- **Every slide has speaker notes.** They hold the full numbers, the caveats and the reasoning that did not fit on the slide.
- **Every number has a source in the notes**: the file, document, revision or date it came from, and how it was measured (for example hardware, sample count, or "frequency not locked"). Do not put a number on a slide that you cannot source.
- Right-align numeric table columns (`---:`), and give units.
- Put identifiers, commands and paths in backticks.
- Keep the tone factual: show what was done and what it measured, and state limits plainly instead of selling.

## Preview and publish

The page fetches `slides.md`, so serve it over HTTP; opening `index.html` from disk does not work:

```sh
python3 -m http.server 8000   # then open http://localhost:8000/<deck>/
```

Check every new or changed slide in the browser, including the speaker view (`S`), before pushing.

On every push to `main`, `.github/workflows/static.yml` generates the root `index.html` (a list of every `*/index.html` by its `<title>`) and deploys the repository to GitHub Pages. That root `index.html` is git-ignored: never write or commit it. When you add a deck, add its row to the table in `README.md`.

## Commits

- Create every commit with `git commit -s -S`: `-s` adds the `Signed-off-by` trailer, `-S` signs the commit.
- Never add a `Co-authored-by` trailer, for people or for AI tools.
- Write the message in the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format, for example `feat(red): add a quote layout` or `docs: describe the themes`.
