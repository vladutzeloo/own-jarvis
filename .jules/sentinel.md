## 2024-06-16 - Added Content Security Policy to apps/jarvis-desktop
**Vulnerability:** Missing Content Security Policy (CSP) in the frontend application could lead to Cross-Site Scripting (XSS) and other data injection attacks.
**Learning:** React/Vite development requires a carefully crafted CSP that allows 'unsafe-inline' for scripts and styles to support Hot Module Replacement (HMR). Additionally, 'connect-src' must include WebSocket connections (ws: wss:) for HMR to function correctly.
**Prevention:** Implement a strong default Content Security Policy early in the development lifecycle, adjusting directives as necessary to support development features while maintaining security.
