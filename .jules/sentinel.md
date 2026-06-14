## 2026-06-14 - Content Security Policy added to Vite frontend
**Vulnerability:** The application was missing Content Security Policy (CSP), exposing it to potential XSS attacks.
**Learning:** Adding CSP to a Vite application requires `script-src 'unsafe-inline'` and `connect-src ws: wss:` to prevent breaking Hot Module Replacement (HMR) during local development. Additionally, `connect-src` and `img-src` must include `https:` to allow external API requests and image loading.
**Prevention:** Ensure any future CSP modifications maintain these required directives for Vite compatibility and always test local development explicitly after CSP changes.
