# Project Map

Last reviewed: 2026-12-02

## Purpose

MySpaces is a marketing and help website for a browser workspace manager. The repository contains public marketing pages, SEO utilities, prerendering, and live article retrieval. This describes source configuration, not externally verified deployment state.

## Architecture

- **UI:** React 19 with Vite and the React plugin; primary app composition is in `src/App.jsx`, entry points in `src/main.jsx` and `src/entry-server.jsx`.
- **Purchase return:** the `/` route checks for Polar's `checkout_id`, then renders a buyer license view. It removes query parameters from browser history and calls the server-side `purchase-license` function, which verifies a succeeded checkout and returns only that checkout customer's granted lifetime keys.
- **Content and route metadata:** `src/content.js` holds site details, nav, plans, FAQs, and route data. `src/seo.js` builds per-route metadata, JSON-LD, and sitemap content.
- **Articles:** `src/articleApi.js` fetches public article data from the Articles Dashboard Worker API for the `myspaces` site slug.
- **Static output:** `npm run build` runs Vite and `scripts/prerender.mjs` to generate route HTML and `dist/sitemap.xml`.
- **Edge behavior:** `functions/_middleware.js` redirects legacy Pages hostnames to `https://www.myspaces.app` while preserving path and query.
- **Styling:** `src/styles.css`; static images and browser assets are in `public/`.

## Pages

The README lists home, pricing, articles and article slugs, about, contact, help centre, privacy, terms, and what's new. Treat the current route list in `src/content.js` and prerender script as the source when adding or removing pages.

## Main code paths

| Area | Paths |
|---|---|
| UI and page routing | `src/App.jsx`, `src/main.jsx` |
| Site and route data | `src/content.js` |
| SEO and structured data | `src/seo.js` |
| Article API integration | `src/articleApi.js` |
| Prerendering | `src/entry-server.jsx`, `scripts/prerender.mjs` |
| Host redirects | `functions/_middleware.js` |

## Commands

`npm run dev`, `npm run build`, and `npm run preview`. The package manifest does not define a dedicated test or lint command.
