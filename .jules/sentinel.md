## 2024-11-25 - Content Security Policy with Vite

**Vulnerability:** Missing Content Security Policy allows execution of untrusted inline scripts and arbitrary network connections.

**Learning:** When adding a CSP via `<meta>` tag to a Vite application, standard restrictive policies (like `script-src 'self'`) will break local development because Vite's Hot Module Replacement (HMR) relies on inline scripts injected during development and uses WebSockets. Furthermore, external APIs and image CDNs must be accounted for. The CSP must explicitly include `script-src 'unsafe-inline'` and `connect-src ws: wss:` to allow Vite's dev server to function, alongside necessary `https:` rules.

**Prevention:** Always test CSP changes in the local dev environment (`npm run dev`) and ensure dev-specific networking (HMR WebSockets) are permitted by the policy. Use `.env` flags or separate headers on the deployment server if stricter policies are required in production vs. development.