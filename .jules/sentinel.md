## 2024-01-30 - [Vercel Edge] ESLint Configuration Gap
**Vulnerability:** `process` is undefined in Edge Runtime contexts, but ESLint flags it as an error, leading to potential suppression of all undefined variable checks if `/* eslint-disable no-undef */` is used indiscriminately.
**Learning:** Vercel Edge functions support `process.env` but standard ESLint environments do not include it as a global.
**Prevention:** Use `/* global process */` at the top of Edge Function files or configure `eslint.config.js` to define `process` as a global for `api/` files.
