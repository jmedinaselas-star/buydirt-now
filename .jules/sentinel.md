## 2025-02-18 - [LLM Output Leakage]
**Vulnerability:** `api/analyze-invoice.js` returned `raw: text` (the raw LLM response) to the client when JSON parsing failed.
**Learning:** This exposes internal prompts and potential PII or hallucinated data to the end user, bypassing sanitization.
**Prevention:** Catch blocks must never return raw external API responses. Always return generic error messages to the client and log details server-side.
