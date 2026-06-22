## 2024-06-22 - Missing Content Security Policy in Vite Single Page App
**Vulnerability:** The Vite React single-page application at `apps/jarvis-desktop` lacks a Content Security Policy (CSP).
**Learning:** In a completely static frontend app (no backend rendering it with headers), the only way to enforce a CSP locally without a custom reverse proxy or server configuration is to use a `<meta http-equiv="Content-Security-Policy">` tag in `index.html`. Even a basic policy provides defense-in-depth against XSS. Note: `script-src` must include `'unsafe-inline'` during local development with Vite for HMR to work, and `connect-src` must include `ws: wss:` and `https:`.
**Prevention:** Include a baseline CSP in `index.html` from day one for all client-side applications.
