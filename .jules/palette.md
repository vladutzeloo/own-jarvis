## 2024-06-30 - Focus Management in Single Page Apps
**Learning:** In a single-page app architecture like `apps/jarvis-desktop`, adding a "Skip to main content" link isn't enough; the target container (e.g. `<main>`) must explicitly have `tabIndex={-1}` and `focus:outline-none` so it can receive programmatic focus without displaying an unwanted focus ring when users jump to it.
**Action:** Always verify target containers for skip links have both `tabIndex={-1}` and outline suppression classes.
