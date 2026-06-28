## 2024-06-28 - Client-Side App Security Focus
**Vulnerability:** A purely client-side static React/Vite app lacks a Content Security Policy (CSP), exposing it to potential XSS attacks or unintended source loading.
**Learning:** Because the app lacks a backend API or server-side database handling, server-side vulnerabilities (like SQL injection or SSRF) are not applicable. Security efforts must focus on front-end defense layers like CSP configurations and XSS prevention.
**Prevention:** Implement strict CSPs via `<meta>` tags (or headers if served dynamically), ensuring exceptions like `script-src 'unsafe-inline'` and `connect-src ws: wss:` are included *only* as needed to prevent breaking Vite's Hot Module Replacement (HMR) during local development.
