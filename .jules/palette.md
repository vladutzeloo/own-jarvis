## 2024-06-15 - Skip to Main Content in SPAs
**Learning:** When adding "Skip to main content" links in Single Page Applications (like React/Vite), it's not enough to just add the anchor link. The target `<main>` container needs `tabIndex={-1}` and `focus:outline-none` to guarantee proper programmatic focus management across route re-renders without confusing visual focus outlines.
**Action:** Always pair a skip link with a programmatic focus target container that specifically disables default focus outlines but accepts programmatic focus via `tabIndex={-1}`.
