# SyntaxSouq.github.io

Personal portfolio site for **Syntax Souq** — live at https://SyntaxSouq.github.io/

A single self-contained `index.html` (no build step): light/dark theme, a curated
project grid, and a contact block. Repo star/language badges and account stats are
pulled live from the GitHub REST API at page load, and degrade gracefully offline.

## Structure

- `index.html` — the whole site (inline CSS design tokens + a small script).
- `.nojekyll` — tells GitHub Pages to serve files as-is (skip Jekyll processing).

## Editing

Open `index.html` in any editor. Project cards are plain `<article class="card">`
blocks in the `#projects` grid; the contact details live in the `#contact` card.
Theme colors are CSS variables in `:root` / `[data-theme="dark"]`.

## Publishing

The repository is named `SyntaxSouq.github.io`, so GitHub Pages serves the default
branch from `/` automatically at `https://SyntaxSouq.github.io/`. Pushing to `main`
updates the site.
