
## 2024-05-24 - SPA Focus Management for Skip Links
**Learning:** In single-page applications (SPAs) like Jarvis Desktop, adding a "Skip to main content" link requires the target container (e.g., `<main>`) to have `tabIndex={-1}` and an explicit `focus:outline-none` class. This guarantees proper focus management across view changes without trapping focus or showing an unwanted focus ring around the entire main content area when activated.
**Action:** Whenever implementing a skip link in an SPA layout wrapper, always verify the target anchor element has `tabIndex={-1}` and `focus:outline-none`.
