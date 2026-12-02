# Project Instructions

## Persistent project memory

- Consult relevant project documentation before implementing changes.
- Record significant changes, decisions, fixes, and new ideas.
- Update relevant documentation after completing tasks.
- Never silently remove or overwrite existing functionality.
- Preserve previously agreed requirements and design decisions.
- Record unfinished tasks so future sessions can continue them.
- Run relevant regression tests before marking work complete.
- Keep documentation concise, accurate, and synchronized with the codebase.
- Never invent historical decisions or mark unverified features as completed.
- Use [PROJECT.md](PROJECT.md) as the architecture map and [TASKS.md](TASKS.md) as the handoff list. Record confirmed decisions, completed work, and verified priorities in their respective memory files.

## Documentation practice

- Treat source code, deployment configuration, and checked-in docs as evidence; distinguish local configuration from live provider state.
- Read existing memory files before edits and preserve unrelated history.
- Date new entries using the current local date. Do not reconstruct history from assumptions.

## Site contracts

- Route metadata, product copy, external URLs, and article routes are partly data-driven from `src/content.js`; keep route behavior and SEO data in sync.
- The article content comes from the configured Articles Dashboard API in `src/articleApi.js`; do not replace it with hardcoded content without an explicit requirement.
- Keep prerendered output generation in `scripts/prerender.mjs` aligned with the routes and SEO utilities.
