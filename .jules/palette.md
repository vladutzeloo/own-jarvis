
## 2023-10-25 - Skip to Main Content in Single Page Apps
**Learning:** In single-page applications (like React Router), 'Skip to main content' links need explicit focus management. Just adding `id="main-content"` isn't enough; the target container must have `tabIndex={-1}` and `focus:outline-none` so it can programmatically receive focus without showing a confusing focus outline to keyboard users, ensuring the next Tab press naturally continues into the main content area.
**Action:** Always add `tabIndex={-1}` and `focus:outline-none` to the `<main>` container when implementing skip links in React/SPA layouts.
