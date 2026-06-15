## 2025-02-23 - Added Content Security Policy (CSP)
**Vulnerability:** The application was missing a Content Security Policy (CSP), leaving it potentially vulnerable to Cross-Site Scripting (XSS) and data injection attacks if a vulnerability were introduced elsewhere.
**Learning:** Adding a CSP via `<meta>` tags in Vite applications requires specific directives (`script-src 'unsafe-inline'`, `connect-src ws: wss:`) to ensure Hot Module Replacement (HMR) continues to function correctly during local development.
**Prevention:** Implement strict but pragmatic CSPs early in the development lifecycle and test locally to ensure they don't break developer experience features like HMR.
