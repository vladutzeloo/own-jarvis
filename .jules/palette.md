## 2026-06-15 - Single-Page App Focus Management for Skip Links
**Learning:** In a single-page application (SPA), simply providing a `href="#main-content"` skip link isn't enough because the target container might lose programmatic focus capabilities across route changes or re-renders if it lacks `tabIndex={-1}`.
**Action:** Always ensure the target container (like `<main>`) of a skip link has `tabIndex={-1}` and an explicit `focus:outline-none` class to guarantee proper focus management and avoid trapping focus or showing confusing visual artifacts.
