# Decisions and Observed Contracts

This log separates explicit decisions from implementation facts. No undocumented product history is inferred.

## 2026-11-24 — Persistent project memory

- **Decision:** Keep durable project context in the six root memory files so future sessions can resume without manual reminders.
- **Source:** User request on 2026-11-24.

## Observed implementation contracts

- The site uses route-specific SEO metadata and prerendered HTML; metadata, route definitions, and sitemap generation are related through `src/content.js`, `src/seo.js`, and `scripts/prerender.mjs`.
- Public articles are loaded from the Articles Dashboard API using site slug `myspaces` in `src/articleApi.js`.
- The Cloudflare Pages middleware canonicalizes legacy Pages hostnames to `https://www.myspaces.app` and preserves the URL path and query.
- Install and lifetime purchase URLs are configured in `src/content.js`; check current destinations before changing user-facing links.
- Polar checkout returns to the website root with a checkout ID and customer session token. The success view uses the customer session to retrieve the buyer's own granted MySpaces lifetime key and removes the query string from browser history. Sandbox return URLs must include `polar_environment=sandbox`; production API is the default.

Record historical decisions only when their source is explicit. Put proposed work in `TASKS.md` until approved.
