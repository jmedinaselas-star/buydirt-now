## 2025-02-04 - Data Leakage in AI Proxy
**Vulnerability:** The `analyze-invoice` API endpoint was exposing raw LLM outputs and internal error stack traces to the client when JSON parsing failed or exceptions occurred. It also lacked CORS protection.
**Learning:** When acting as a proxy for an LLM, returning the "raw" text upon a parsing error allows the client to see potentially sensitive prompt data or PII that the LLM might have hallucinated or included.
**Prevention:** Implement strict error sanitization. Never return raw upstream responses in error objects. Use generic error messages for the client and log detailed errors securely on the server. Explicitly configure CORS for serverless functions.
