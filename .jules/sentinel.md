## 2026-01-31 - Hardcoded Gemini API Key in git-tracked .env

**Vulnerability:** A `GEMINI_API_KEY` was hardcoded in the `.env` file, which was not included in `.gitignore` and thus was tracked by git. This exposed the private API key to anyone with access to the repository history.

**Learning:** Secrets should never be committed to version control. Even if a file is named `.env`, it is not automatically ignored by git. Developers must explicitly add sensitive files to `.gitignore`.

**Prevention:**
1.  Always add `.env` (and other secret files) to `.gitignore` immediately upon project creation.
2.  Use `.env.example` to provide a template for required environment variables without including real secrets.
3.  Use tools like `git-secrets` or pre-commit hooks to scan for secrets before committing.
