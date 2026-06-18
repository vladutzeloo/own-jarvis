## 2024-11-20 - Skip Links and Focus Management in SPAs
**Learning:** In single-page applications (SPAs), adding a "Skip to main content" link requires setting the target `<main>` container with `tabIndex={-1}` and `focus:outline-none`. This ensures proper focus management across re-renders without trapping focus or introducing confusing visual artifacts for keyboard users.
**Action:** When adding skip links to layout wrappers or major sections, always include these focus attributes on the target container to maintain proper keyboard navigation and accessibility standards.
