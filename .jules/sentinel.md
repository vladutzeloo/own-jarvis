## 2026-06-02 - Content Security Policy implementation
**Vulnerability:** Missing Content Security Policy (CSP), allowing potential execution of unauthorized scripts and data exfiltration.
**Learning:** Implementing CSP in Vite requires specific directives (`script-src 'unsafe-inline'` and `connect-src ws: wss:`) to maintain Hot Module Replacement (HMR) without breaking development functionality.
**Prevention:** Ensure base CSP is included in `index.html` from the start of new projects, with appropriate overrides for dev tools documented.
