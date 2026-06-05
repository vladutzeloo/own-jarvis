## 2024-06-05 - Explicit Focus Rings in Dark, Glow-heavy Interfaces
**Learning:** In dark-themed applications that rely heavily on glow effects (like the Jarvis interface), browser-default focus indicators are often invisible or have insufficient contrast.
**Action:** Always provide explicit `focus-visible` styles with extended focus rings and offset backgrounds (`focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2 focus-visible:ring-offset-bg`) to guarantee visible contrast for keyboard users.
