## 2024-06-11 - Implement Content Security Policy in Vite App
**Vulnerability:** The Vite React application `apps/jarvis-desktop` was missing a Content-Security-Policy (CSP) header, which could allow malicious scripts to be executed.
**Learning:** Adding a basic CSP via the `<meta>` tag in `index.html` broke Vite's HMR because it restricted inline scripts and WebSockets.
**Prevention:** Always include `script-src 'self' 'unsafe-inline'` and `connect-src 'self' ws: wss: https:` in the CSP for Vite applications to ensure the development environment and API requests function correctly, but these should ideally be stricter in production builds or handled via server headers.
