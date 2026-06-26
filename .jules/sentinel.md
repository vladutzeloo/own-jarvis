## 2024-06-26 - Content Security Policy for Vite Applications
**Vulnerability:** XSS (Cross-Site Scripting) risk due to missing CSP headers in the main `index.html`.
**Learning:** When implementing CSP for Vite-based development and HMR, it's critical to include `connect-src ws: wss: https:` and `script-src 'unsafe-inline'`. Blocking these will silently break local development hot-reloading by severing the Vite WebSocket connection.
**Prevention:** Include these specific `unsafe-inline` and WebSocket allowances in base CSP configurations for Vite projects to balance defense-in-depth with developer experience.
