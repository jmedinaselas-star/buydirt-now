## 2025-02-01 - [CRITICAL] Hardcoded API Key in Tracked Environment File
**Vulnerability:** The `.env` file containing the `GEMINI_API_KEY` was tracked by git, exposing the secret in the repository history.
**Learning:** Even if a file is listed in `.gitignore` later, files already tracked by git remain tracked. Explicit removal via `git rm --cached` is required.
**Prevention:** Always add `.env` to `.gitignore` during project initialization. Use pre-commit hooks to scan for secrets before committing.
