## 2024-06-29 - Focus Management in SPA Content Areas
**Learning:** When adding "Skip to main content" links in single-page applications, ensuring the target `<main>` container has `tabIndex={-1}` is essential for it to programmatically receive focus, but it can introduce confusing visual artifacts for keyboard users if it lacks `focus:outline-none`.
**Action:** Always apply `tabIndex={-1}` alongside `focus:outline-none` when setting up focusable wrapper containers to maintain clean keyboard navigation and accessibility standards without visual clutter.
