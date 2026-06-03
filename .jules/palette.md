## 2024-05-24 - Accessibility improvements in standard layout patterns

**Learning:** Standard sidebar-main content layout patterns are heavily used but frequently lack keyboard navigation shortcuts (e.g., "Skip to main content") which are crucial for keyboard-only users navigating past standard nav links repeatedly. Additionally, in dark-themed, visually glowing interfaces, standard browser focus states are often entirely swallowed by the background or custom visual treatments, rendering them effectively invisible.

**Action:** Whenever implementing or refactoring standard layout wrappers or custom interactive components, explicitly add "Skip to main content" links (routing to a `<main tabIndex={-1} focus:outline-none>`) and always use explicitly defined, high-contrast extended focus rings (e.g., `focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2 focus-visible:ring-offset-bg`) to guarantee focus state visibility.
