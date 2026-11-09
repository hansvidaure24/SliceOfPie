# Security

## Reporting a vulnerability

If you find a security issue, please email **hansvidaure24@gmail.com** instead of opening a public issue. I'll acknowledge within 48 hours.

## Security model

- **No server.** All data stays on the device — there is no backend to compromise.
- **No analytics, no cookies, no tracking.**
- **Strict Content-Security-Policy:** no inline script, no `eval`. The policies are in `security-headers.json` and a test keeps `vercel.json` in sync.
- **OCR runs on-device** in a Web Worker. Receipt photos never leave the browser.
- **Bill history** is stored in IndexedDB, which is origin-scoped and not accessible to other sites.
