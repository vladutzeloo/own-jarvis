## 2024-05-24 - CSP Configuration for Vite Applications

**Vulnerability:** Missing Content Security Policy (CSP) allowed potentially insecure inline scripts and unlimited connections, exposing the app to Cross-Site Scripting (XSS) risks.
**Learning:** When adding CSP via `<meta>` tag to a Vite application, `script-src 'unsafe-inline'` and `connect-src ws: wss:` are required to not break Vite's Hot Module Replacement (HMR) during local development.
**Prevention:** Always ensure CSP configurations for Vite frontend applications allow for HMR connections while enforcing restrictiveness elsewhere.
