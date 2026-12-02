# Roadmap

This file tracks maintenance direction. No separately approved product roadmap was found in the reviewed repository.

## Maintenance priorities

1. Keep route data, prerender output, canonical metadata, and sitemap aligned.
2. Preserve live article API behavior and the legacy hostname redirect when updating site routes.
3. Verify external store and payment destinations before changing claims or links.
4. Complete and deploy the purchase flow only after the payment provider can accept production payments and the purchase-license function, success URL, and license email path are verified. Local `src/content.js` points to Polar, but the Polar dashboard reported payments denied on 2026-12-02; the public site still points to Lemon Squeezy.

Add product roadmap commitments only after explicit approval. Record unapproved proposals in `TASKS.md`.
