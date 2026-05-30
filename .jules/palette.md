## 2024-05-30 - Keyboard Accessibility in Dark Theme UI
**Learning:** Due to the dark-themed, glow-heavy interface, standard browser focus indicators are often invisible or have low contrast against background elements.
**Action:** Always include explicit `focus-visible` styles with extended focus rings (`focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2 focus-visible:ring-offset-bg`) on custom interactive elements to guarantee visible contrast. Add `focus:outline-none` to remove the default browser outline and prevent double-ringing.
