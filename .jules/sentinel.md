## 2025-06-21 - [Initial Review]
**Vulnerability:** Missing Content Security Policy (CSP) header on `apps/jarvis-desktop/index.html` allowing XSS attacks.
**Learning:** Default Vite React setup does not include security headers.
**Prevention:** Implement CSP via `<meta>` tag, but follow specific memory constraints to not break Vite HMR.
