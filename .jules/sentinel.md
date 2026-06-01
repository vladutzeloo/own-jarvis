## 2024-06-01 - Content Security Policy in Vite applications
**Vulnerability:** Missing Content Security Policy (CSP) allowed potentially insecure resources to load in the application.
**Learning:** Vite relies on 'unsafe-inline' script execution and WebSocket connections (ws:, wss:) to enable Hot Module Replacement (HMR) during local development. Therefore, strict CSP must accommodate these needs specifically to function in development without crippling the application.
**Prevention:** Always implement a baseline CSP in web applications right from the beginning, ensuring specific developer tooling needs are addressed without compromising security entirely (e.g. `script-src 'self' 'unsafe-inline'` and `connect-src 'self' ws: wss: https:`).
