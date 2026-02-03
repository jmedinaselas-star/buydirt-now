## 2025-02-03 - [Critical] Hardcoded .env file in git
**Vulnerability:** The `.env` file containing the production `GEMINI_API_KEY` was tracked in git, exposing the secret to anyone with repository access.
**Learning:** Even if a file is named `.env`, it is not automatically ignored by git. Developers must explicitly add it to `.gitignore` before the first commit.
**Prevention:** Always initialize projects with a comprehensive `.gitignore` that includes `.env`. Use `.env.example` for templates.

## 2025-02-03 - [High] Raw LLM Output Leakage
**Vulnerability:** The API endpoint returned the raw text response from the LLM when JSON parsing failed. This could leak internal prompts or PII if the model output was unexpected.
**Learning:** Never echo untrusted upstream responses directly to the client in error messages.
**Prevention:** Sanitize all error responses. Log raw details server-side only. Return generic error messages to the client.
