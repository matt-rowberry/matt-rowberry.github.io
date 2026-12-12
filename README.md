# Portfolio site

A Quarto website.

## Before the first render

1. Optional: add a citation style such as `apa.csl` from the Zotero style repository and name it with a `csl:` line in `publications.qmd`.

## Working on it

- `quarto preview` shows the site and reloads as you edit.
- `quarto render` builds it into `_site/`.
- `quarto publish gh-pages` publishes to GitHub Pages; `quarto publish quarto-pub` publishes to Quarto Pub.

## Layout

| File | What it holds |
|---|---|
| `_quarto.yml` | Site title, navigation and theme |
| `index.qmd` | Home page: headline, short text, links to the themes |
| `research/*.qmd` | One page per theme, with its outputs list |
| `publications.qmd` | Built from `references.bib` |
| `earlier.qmd` | Background in tectonic geomorphology |
| `styles.css` | Small style changes |
