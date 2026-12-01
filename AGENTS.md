# Repository Guidelines

## Project Structure

This is a static BeTheFirst landing page. Keep the page in `index.html` and page-specific styles in `site.css`. Shared visual assets and local images belong under `assets/`; generated landing-page illustrations belong in `assets/img/illustrations/`. Contributor and product context live in `AGENTS.md` and `PRODUCT.md`. Use the supplied `assets/system.js` and `assets/layout/layout.js` for shared behavior.

## Development

There is no package manager or build step. From the repository root, run `python -m http.server 8000` and open `http://localhost:8000/`. A static server is recommended so modules and local assets load as expected.

## Style and Content

Use semantic HTML, responsive CSS, descriptive class names, and browser-native JavaScript. Follow `DESIGN.md` for visual direction; preserve the established section order, layout, and animation hooks unless a task explicitly requests a change. Preserve shared design tokens in `assets/system.css`; keep page-specific rules in `site.css`. Use local Phosphor SVGs from `assets/icons/phosphor/` for generic interface icons, keep their weight consistent, and retain the included license. Official platform marks may be used for platform-specific rows. Maintain keyboard access, visible focus, useful image alt text, and reduced-motion support. Keep claims factual: do not add customer logos, testimonials, prices, campaign results, or named integrations without supplied evidence.

## Assets and Configuration

Store photographs in `assets/img/` and include their source and license in the credits page. Put generated illustrations in `assets/img/illustrations/`. Stock photos are stand-ins and must not be presented as BeTheFirst's own team or client work. Replace the `.example` contact destination in `index.html` with a real inbox before launch. Do not commit credentials or private customer information.

## Changes and Review

Use concise, imperative commit subjects (for example, `Add campaign services section`). Pull requests should describe the user-facing change and include desktop and mobile screenshots for visual changes. There is no automated test suite; list any manual review performed.
