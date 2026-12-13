# Visual architecture
- Keep the cross-platform visual system in src/index.css and shared UI primitives; semantic tokens preserve all existing themes.
- Use continuum-page-title, continuum-list and continuum-list-row for primary journal lists; shared classes keep spacing and hierarchy consistent.
- Use pointer-coarse CSS for comfortable touch targets without making dense desktop controls oversized.
- Visual revisions must not change journal persistence, search rules, account access or workspace behavior.
