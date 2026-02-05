## 2025-02-18 - [Vercel Edge & LLM Security]
**Vulnerability:** `api/analyze-invoice.js` leaked raw LLM responses to the client when JSON parsing failed, potentially exposing internal prompts or PII. It also lacked CORS headers, blocking valid cross-origin usage.
**Learning:** Vercel Edge Functions require manual CORS handling (OPTIONS method & headers). LLM outputs must be treated as untrusted and never returned raw to the client on error.
**Prevention:** Always sanitize error messages. Use a `CORS_HEADERS` constant and handle `OPTIONS` requests explicitly. Never return `error.message` or `raw` response bodies from LLMs.
