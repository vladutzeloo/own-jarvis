
## 2024-05-18 - Keyboard Navigation with skip-to-content Link
**Learning:** When adding "Skip to main content" functionality for screen readers and keyboard navigation, the main element itself needs specific focus handling to avoid layout shifts or focus trapping. Relying just on `id` isn't enough; explicit `.focus-visible:ring-*` classes should be used throughout interactive elements within the application to maintain uniform focus contrast, especially in dark-themed environments.
**Action:** Always verify that `<main>` tags (and other containers) correctly support tabindex `{-1}` and `focus:outline-none` when acting as a skip-nav target, and standardize keyboard-navigable links with `focus-visible` over plain `focus` to not disrupt mouse-users.
