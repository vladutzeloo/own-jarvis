## 2024-06-04 - Keyboard Navigation Visibility
**Learning:** In a dark-themed, glow-heavy interface, default browser focus rings are often invisible.
**Action:** Always include explicit `focus-visible` styles with extended focus rings (`focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2 focus-visible:ring-offset-bg`) on interactive elements like navigation links. Additionally, always include a 'Skip to main content' link pointing to a main container with `tabIndex={-1}` and `focus:outline-none` for proper keyboard accessibility.
