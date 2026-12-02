# Changelog

Only verified repository changes are recorded. Dates use Asia/Kuala_Lumpur.

## 2026-12-02

- Updated the MySpaces X/Twitter profile link to `https://x.com/myspaces_ext` in the shared social links and SEO structured data.
- Updated Instagram and X links to the user-provided Oilor profiles in the shared social links and SEO structured data; Threads and Reddit remain unchanged pending their Oilor profile URLs.
- Updated Instagram, Threads, X, and Reddit destinations to the user-provided Oilor profiles. Updated X card metadata to `@oilor_dev` and synchronized the SEO structured-data profile list.
- Verified the static production build with `npm run build`. Production deployment remains blocked pending a working payment provider and purchase-flow verification; see `TASKS.md`.

## 2026-11-24

- Added the persistent project-memory files with the verified architecture, site contracts, and maintenance rules.
- Added a Polar purchase success view that displays the buyer's granted lifetime license key, supports copy-to-clipboard, and provides activation steps. It removes session credentials from the address bar before fetching the license from Polar's customer portal API.
- Changed the public Lifetime pricing CTA to the existing Polar production checkout link.
- Updated purchase return to call the `purchase-license` server function with Polar's checkout ID. The function verifies payment and product entitlement before returning the matching customer's license.
- The production build and live deployment remain unverified; see `TASKS.md`.

## Earlier history

No prior changelog was present. Do not reconstruct dated history; consult Git history if required.
