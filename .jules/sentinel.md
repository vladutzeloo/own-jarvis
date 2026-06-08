## 2026-06-08 - Added Content Security Policy (CSP)
**Vulnerability:** The Vite React application `apps/jarvis-desktop` was missing a Content Security Policy (CSP), which is a critical defense-in-depth mechanism against Cross-Site Scripting (XSS) and other code injection attacks.
**Learning:** Vite applications require specific CSP directives during development (e.g. `connect-src ws: wss:`, `script-src 'unsafe-inline'`) to allow Hot Module Replacement (HMR) to function without breaking.
**Prevention:** Always ensure new web applications, even those primarily running locally or serving static files, include a robust baseline CSP configured to allow necessary framework tooling while restricting untrusted sources.
