## 2024-06-27 - Vite CSP Configuration Pattern
**Vulnerability:** Missing Content-Security-Policy (CSP) headers in the client application, increasing risk of Cross-Site Scripting (XSS) and data injection attacks.
**Learning:** Adding a strict CSP can inadvertently break Vite's local development environment (HMR) because Vite relies on inline scripts and WebSocket connections.
**Prevention:** Always ensure CSP configurations in Vite projects include `script-src 'unsafe-inline'` and `connect-src ws: wss:` alongside necessary external API and image sources (`https:`) to maintain HMR functionality without sacrificing client-side security.
