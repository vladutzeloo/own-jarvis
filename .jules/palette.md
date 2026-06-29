## 2024-06-29 - Skip Link Focus Management in SPAs
**Learning:** When adding "Skip to main content" links in Single Page Applications like Jarvis Desktop, the target `<main>` container must explicitly have `tabIndex={-1}` and `focus:outline-none`. If omitted, programmatic focus fails or introduces confusing visual focus rings that trap users across re-renders.
**Action:** Always verify that layout wrappers have a skip link pointing to a container that properly manages keyboard focus without visual artifacts.
