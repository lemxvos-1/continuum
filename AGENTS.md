# Visual architecture
- Keep the cross-platform visual system in src/index.css and shared UI primitives; semantic tokens preserve all existing themes.
- Keep fixed app screen headings visually hidden with sr-only, while preserving editable document/entity titles and section headings; this removes redundant screen labels without losing accessible page names.
- Use continuum-section-title, continuum-list and continuum-list-row for sections and journal lists; shared classes keep spacing consistent.
- Use continuum-settings-row, continuum-status-card and continuum-reading for preferences, auth status and Markdown pages; this prevents one-off visual treatments.
- Use pointer-coarse CSS for comfortable touch targets without making dense desktop controls oversized.
- Visual revisions must not change journal persistence, search rules, account access or workspace behavior.
- Group content with borderless semantic surfaces and inset hairline separators; reserve outlines for functional controls and visible focus, not decorative card frames.
