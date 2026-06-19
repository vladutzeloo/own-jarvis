## 2024-05-14 - Skip to main content links
**Learning:** Single-page applications (SPAs) built with React/Vite often lack a skip-to-main-content link, which is crucial for keyboard and screen reader accessibility so users can bypass repetitive navigation links.
**Action:** When working on SPAs, verify the layout wrapper includes a visually hidden 'Skip to main content' link that becomes visible on focus and correctly points to the main content area, which should be focusable via `tabIndex={-1}` and `focus:outline-none`.
