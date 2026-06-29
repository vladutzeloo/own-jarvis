## 2025-06-29 - [Vite Content Security Policy (CSP)]
**Vulnerability:** Missing Content Security Policy (CSP) headers leaving the application vulnerable to XSS and injection attacks.
**Learning:** Adding a CSP header via `<meta>` tag in `index.html` requires `script-src 'unsafe-inline'` to not break Vite's Hot Module Replacement (HMR) during local development, and requires `connect-src ws: wss:` for HMR websockets.
**Prevention:** When creating new Vite single-page applications, implement CSP `<meta>` tags early in development, ensuring `connect-src ws: wss:` and `script-src 'unsafe-inline'` are allowed to support Vite's local dev tools without disabling protection completely.
