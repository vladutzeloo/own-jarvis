## 2026-06-30 - Skip to Content Focus Management
**Learning:** In SPAs like Jarvis Desktop, skip-to-content links require specific handling. The target container must have `tabIndex={-1}` and `focus:outline-none`. This ensures proper focus management across re-renders without trapping focus or introducing confusing visual artifacts for keyboard users.
**Action:** Always pair "Skip to main content" links with a `<main tabIndex={-1} className="focus:outline-none">` container to maintain a11y standards.
