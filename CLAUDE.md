# Project Rules: cdebuys.github.io

## Stack & Constraints
- **Vanilla HTML5 and CSS only.** No frameworks, preprocessors, bundlers, or build steps.
- **Zero external dependencies.** No Google Fonts, CDN scripts, or third-party CSS libraries. Use clean system font stacks.
- **Minimal JavaScript.** Only add vanilla JS if strictly needed (e.g., a light/dark theme toggle); the site must work cleanly with JS disabled.
- **Relative paths only** (e.g., `./style.css`, `./work.html`, `./assets/...`) so the site works identically on `cdebuys.github.io`, a custom domain, or `python3 -m http.server`.

## Site Structure
- Flat 3-page layout at the repo root:
  - `index.html` (Home / overview)
  - `work.html` (Projects, industry, technical writing)
  - `about.html` (Bio, background, links)
- Single shared stylesheet: `style.css`
- Static media in `assets/`

## Design System
- Define all colors, typography, spacing, and radii as CSS custom properties (`:root`) in `style.css`.
- Support both light and dark modes via `prefers-color-scheme` (with clean contrast in both).
- Mobile-first, responsive layout that scales cleanly across phone, tablet, and desktop viewports.
- Semantic HTML (`<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`), accessible contrast, and keyboard-visible focus states.

## Content & Repo Hygiene
- Do not invent biographical details, employers, project metrics, or links—use explicit placeholders or ask if content is missing.
- Keep `styleguide.html` strictly as a temporary Phase 3 artifact; remove it before final launch.
