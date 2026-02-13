## 2025-02-19 - [API Leakage via Raw Error Response]
**Vulnerability:** The API endpoint `api/analyze-invoice.js` was returning the raw text response from the LLM when JSON parsing failed.
**Learning:** Returning `raw: text` in error objects is a dangerous pattern that can expose internal prompts, PII, or unexpected model outputs to the client.
**Prevention:** Always sanitize error responses. Log the raw details server-side (`console.error`), but return generic error messages ("Internal server error" or "Failed to parse response") to the client.
