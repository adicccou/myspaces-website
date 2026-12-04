# Changelog

## 2026-12-05 — Remove comparison source note

- Removed the visible source note beneath the MySpaces vs Workona table and tightened the gap before the next section. The comparison table now states the free space counts directly.

## 2026-12-05 — Clarify Workona free-plan limits

- Reworked the comparison to show that Workona currently allows five free spaces but caps space sections, while MySpaces Free includes three spaces, tab-group support, pinned-tab support, and sync for those spaces.
- Added links to Workona's limit guidance and an independent October 2026 source for the five-space figure. Changed the phone layout to display complete, stacked feature cards.

## 2026-12-05 — Publish MySpaces vs Workona comparison

- Added the responsive MySpaces vs Workona feature comparison page, its footer link, route metadata, WebPage/Breadcrumb JSON-LD, prerendered route, and sitemap entry.
- Built from the current `main` source. The Dodo checkout URL was not changed in this release because its Live-mode status remains unverified.

Only verified repository changes are recorded. Dates use Asia/Kuala_Lumpur.

## 2026-12-02

- Updated the MySpaces X/Twitter profile link to `https://x.com/myspaces_ext` in the shared social links and SEO structured data.
- Updated Instagram and X links to the user-provided Oilor profiles in the shared social links and SEO structured data; Threads and Reddit remain unchanged pending their Oilor profile URLs.
- Updated Instagram, Threads, X, and Reddit destinations to the user-provided Oilor profiles. Updated X card metadata to `@oilor_dev` and synchronized the SEO structured-data profile list.
- Verified the production build with `npm run build` for the social-link update.
- Kept the Polar purchase-return work on `codex/myspaces-socials-checkout`; Polar reported payment access denied, so it is not part of `main`. See `TASKS.md`.

## Earlier history

No earlier main-branch changes are documented here. Consult Git history for repository history before this log was created.
