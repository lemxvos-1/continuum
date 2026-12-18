# Visual architecture
- Keep the cross-platform visual system in src/index.css and shared UI primitives; semantic tokens preserve all existing themes.
- Use continuum-page-title, continuum-section-title, continuum-list and continuum-list-row for page hierarchy and journal lists; shared classes keep spacing consistent.
- Use continuum-settings-row, continuum-status-card and continuum-reading for preferences, auth status and Markdown pages; this prevents one-off visual treatments.
- Use pointer-coarse CSS for comfortable touch targets without making dense desktop controls oversized.
- Visual revisions must not change journal persistence, search rules, account access or workspace behavior.
- Group content with borderless semantic surfaces and inset hairline separators; reserve outlines for functional controls and visible focus, not decorative card frames.
- Keep CLASSIC as Black's persisted API value, CHARCOAL as the default, and theme-black as its visual override; existing server preferences must stay compatible.
