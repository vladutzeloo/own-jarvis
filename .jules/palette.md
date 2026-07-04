## 2024-07-04 - Skip to Main Content in SPAs
**Learning:** When adding 'Skip to main content' accessibility links in React single-page applications, setting the target `<main>` container with `tabIndex={-1}` and `focus:outline-none` is critical. This ensures proper focus management across re-renders without trapping focus or showing confusing visual outlines to keyboard users.
**Action:** Always pair a skip link with an explicit target container configured with `tabIndex={-1}` and `focus:outline-none` in SPAs to guarantee reliable focus transfer for keyboard users.
