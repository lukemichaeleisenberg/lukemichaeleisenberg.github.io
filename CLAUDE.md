# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a static personal portfolio site hosted on GitHub Pages at `lukemichaeleisenberg.github.io`. There is no build system or package manager — all files are served directly by GitHub Pages. There are no tests in this repo; `projects/countries/` is covered by Cypress specs in `~/Development/projects/CountriesTestingProject` (see Testing).

## Deployment

Changes pushed to the `master` branch are automatically deployed via GitHub Pages. There is no build step.

To preview locally, use any static file server, e.g.:
```
python3 -m http.server 8000
```

## Architecture

The site is a flat collection of static HTML/CSS files with no JavaScript framework or bundler.

- `index.html` + `css/main.css` — the main portfolio page (two-column layout: fixed photo on the left, bio/links on the right)
- `icons/font-awesome-4.7.0/` — vendored Font Awesome icons (do not modify)
- `images/` — photo assets referenced by CSS backgrounds
- `LukeEisenbergResume.pdf` — resume linked from the main page. This is the public version, which leaves out client names. Update it only from `~/Desktop/ResumeMaster/LukeEisenbergResumePublic.pdf`, never from the master resume.
- `projects/` — small standalone side projects, each self-contained with their own `index.html` and `main.css`
  - `quote-generator/` — Bootstrap carousel + jQuery app that fetches quotes from the forismatic.com API and supports tweeting them
  - `nasa-tribute/` — tribute page (Bootstrap 3 CSS only)
  - `countries/` — vanilla-JS explorer for the public Countries GraphQL API (`https://countries.trevorblades.com/graphql`); queries are in `QUERIES` at the top of `main.js`. Uses DM Sans/DM Mono and its own `720px` breakpoint.

## Conventions

- No external CSS or JS frameworks on the main site (plain HTML/CSS only); quote-generator and nasa-tribute use Bootstrap 3 (+ jQuery for quote-generator) via CDN
- Fonts loaded from Google Fonts CDN (`Oswald` for headings, `Crimson Text` for body)
- Responsive layout uses a single media query breakpoint at `768px`

## Testing

The Cypress specs for `projects/countries/` live in `~/Development/projects/CountriesTestingProject` (`cypress/e2e/ui.cy.js`) and run against the live GitHub Pages URL, not a local server.

- Keep the `data-cy="..."` attributes in `projects/countries/index.html` and the markup `main.js` renders; renaming or removing one breaks those specs.
- A change only reaches those tests after it is pushed to `master` and Pages redeploys.

## Gotchas

- The hero photo is `images/HIGHRES_smallest.jpg`, set as a CSS background in `css/main.css` and preloaded in `index.html`. If you swap the image, update both places.
- There is no repo `.gitignore`; `.DS_Store` is hidden only by the global `~/.config/git/ignore`. Any new build or tooling output needs its own `.gitignore`.
