---
name: security-audit
description: Daily security scan — secrets, input validation, auth bypass, dependency vulnerabilities
---

<!-- Customize: replace paths and checks with project-specific security patterns. -->

Run a security audit on the project codebase.

## Checks

### 1. Hardcoded Secrets
- Search for hardcoded API keys, passwords, tokens in source files (exclude .env and test fixtures).
- Check for `.env` files accidentally committed: `git ls-files '*.env'`.

### 2. Input Validation Gaps
- Find endpoints that accept user input without validation.
- Find SQL/query construction using string interpolation or concatenation.

### 3. Auth Bypass Paths
- Find endpoints missing authentication decorators/middleware.
- Check for routes excluded from auth that shouldn't be.

### 4. Sensitive Data Exposure
- Find logging statements that might include PII, tokens, or passwords.
- Check error responses for internal state leakage.

### 5. Dependency Vulnerabilities
- Run dependency audit if tool available (pip-audit, npm audit, cargo audit).
- Flag security-critical packages that are outdated.

## Output Format

Report findings grouped by category with file:line references.
If no issues in a category, say "Clean".
End with severity summary: X Critical, Y Warning, Z Info.
Do NOT attempt to fix anything — report only.
