## 2026-05-28 - Missing Content Security Policy
**Vulnerability:** The Jarvis Desktop web application does not implement a Content Security Policy (CSP).
**Learning:** This exposes the application to Cross-Site Scripting (XSS) and data injection attacks if a vulnerability exists elsewhere in the application or its dependencies. Adding a default restrictive CSP with 'self' and explicit allowed origins mitigates this.
**Prevention:** Always implement a basic CSP in index.html or as a header.
