## 2026-06-09 - Missing CSP Headers

**Vulnerability:** The Jarvis Desktop Vite application lacked a Content Security Policy (CSP), leaving it vulnerable to Cross-Site Scripting (XSS) and data injection attacks.

**Learning:** Vite applications require specific CSP directives (`script-src 'unsafe-inline'` and `connect-src ws: wss:`) for local development Hot Module Replacement (HMR) to work properly. Security headers configured via HTML `<meta>` tags are effective for CSP but browsers ignore headers like `X-Content-Type-Options` (nosniff) when set this way.

**Prevention:** Ensure standard CSP headers are included in `index.html` for single-page applications, balancing security with development environment requirements (HMR, external API requests).
