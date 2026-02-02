## 2026-02-02 - Hardcoded API Key in Tracked .env File
**Vulnerability:** The `.env` file containing the `GEMINI_API_KEY` was tracked by git, exposing the secret to anyone with access to the repository.
**Learning:** Checking for `.env` in `.gitignore` is not enough; one must also verify that the file is not already tracked by git using `git ls-files`.
**Prevention:** Always add `.env` to `.gitignore` immediately upon project creation. If accidentally tracked, use `git rm --cached .env` to stop tracking it without deleting the local file.
