## 2024-11-25 - Content Security Policy in Vite Apps
**Vulnerability:** Missing Content Security Policy (CSP) allowed potential Cross-Site Scripting (XSS) and data exfiltration.
**Learning:** When adding a CSP via a `<meta>` tag in a Vite development environment, strict policies can break Hot Module Replacement (HMR). It is critical to include `script-src 'unsafe-inline'` and `connect-src ws: wss:` to maintain HMR functionality while still restricting unauthorized domains.
**Prevention:** Always implement a baseline CSP in single-page applications during initial setup, ensuring HMR requirements are accounted for to prevent developer friction while maintaining a defense-in-depth posture.
