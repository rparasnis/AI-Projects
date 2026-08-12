# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repository currently contains a single project: **`docs/`**, a static personal portfolio site for Rajkiran Parasnis. It's deployed via GitHub Pages from this repo (`rparasnis/AI-Projects`), served from the `main` branch's `/docs` folder at `https://rparasnis.github.io/AI-Projects/` — GitHub Pages only supports serving from a repo's root or a `/docs` folder, which is why the site lives there rather than under a more descriptive folder name. There is no build system, package manager, or test suite — the site is plain HTML/CSS/JS served as-is.

`docs/CLAUDE.md` holds the original content/design brief for the site (target audience, design goals, tech constraints, section list, coding/CSS conventions, git workflow, and response-style expectations) — read it before making changes inside that folder. Note it currently describes a "blue/white/gray, avoid gradients/flashy animation" direction; the live site has since moved to a blue-purple palette with dark mode and floating decorative motion, so treat that doc's aesthetic sections as historical unless/until it's updated to match.

## Working with the site

There is no build, lint, or test command — open `docs/index.html` directly in a browser (or serve the folder with any static file server, e.g. `python -m http.server` from within `docs/`) to preview changes.

### Tech constraints (from `docs/CLAUDE.md`)

- HTML5, CSS3, and vanilla JavaScript only. Do **not** introduce React, Angular, Vue, Bootstrap, Tailwind, or jQuery — the site must stay static and GitHub Pages-compatible.
- No inline CSS or inline JavaScript; keep JS modular and CSS in reusable classes.
- Fonts come from Google Fonts (Inter is currently loaded via `<link>` in `index.html`).

### Structure

- `index.html` — single-page site; each top-level `<section id="...">` (hero, about, summary, skills, projects, certifications, experience, education, achievements, contact) corresponds to a nav link in the header and is the unit of edit for content changes.
- `styles/style.css` — all styling, driven by CSS custom properties defined in `:root`, with light/dark palettes and gradient/shadow tokens (`--gradient-brand`, `--shadow-lg`, etc.). Prefer adding/adjusting variables over hardcoding values.
- `scripts/main.js` — small vanilla-JS behaviors only (mobile nav toggle, theme toggle + persistence, scroll-spy nav highlighting, scroll-reveal, back-to-top). Keep new JS DOM-logic in its own small function, and guard any animation-driving code behind `prefers-reduced-motion`.
- `images/` — SVGs/icons referenced by `index.html` (`favicon.svg`, `hero-illustration.svg`).

### Content and design expectations

- Work in small iterations, one section at a time — do not regenerate the entire page in one pass.
- Preserve existing structure; never overwrite unrelated sections/files.
- Maintain WCAG-conscious semantic HTML (proper heading hierarchy, aria labels on interactive controls like `.nav-toggle` and `#theme-toggle`), keyboard navigability, and sufficient color contrast in both themes.
- Target Lighthouse scores >95 for Performance, Accessibility, SEO, and Best Practices — keep JS minimal, compress/lazy-load images (`loading="lazy"`), and avoid unnecessary DOM manipulation.
- Every page should carry title, meta description, Open Graph tags (including `og:url`), favicon, and canonical URL (see the `<head>` of `index.html` for the current pattern) — keep these pointed at `https://rparasnis.github.io/AI-Projects/`.
- Commit in small, section-scoped commits (e.g. "Add hero section", "Fix mobile layout") rather than large bundled changes.
