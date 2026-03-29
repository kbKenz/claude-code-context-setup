---
paths:
  - "[source-file-patterns]"
last_updated: "[today]"
---

# Security Rules

<!-- Customize paths and rules based on detected auth, data handling, and security patterns. -->

## Authentication (CRITICAL)
- ALWAYS verify authentication on protected endpoints
- NEVER bypass auth checks without explicit approval
- NEVER hardcode API keys, tokens, or secrets — use environment variables

## Input Validation (CRITICAL)
- ALWAYS validate user input at system boundaries
- NEVER use string interpolation in SQL/database queries — use parameterized queries
- NEVER trust client-provided IDs without ownership verification

## Data Protection (HIGH)
- NEVER log sensitive data (PII, tokens, passwords, secrets)
- NEVER expose internal error details in API responses
- NEVER include sensitive data in error messages or exception strings

## Secrets Management (HIGH)
- NEVER commit `.env` files or credentials
- NEVER use environment-specific conditionals (`if ENV == 'production'`) — use settings flags
- API keys come from environment variables, never from code

## Examples

```python
# ❌ WRONG — string interpolation in query
cursor.execute(f"SELECT * FROM users WHERE id = '{user_id}'")

# ✅ CORRECT — parameterized query
cursor.execute("SELECT * FROM users WHERE id = %s", [user_id])

# ❌ WRONG — logging sensitive data
logger.info(f"User data: {user.email}, {user.phone}")

# ✅ CORRECT — log identifiers only
logger.info("Processing user", extra={"user_id": user.id})

# ❌ WRONG — hardcoded secret
API_KEY = "sk-abc123..."

# ✅ CORRECT — from environment
API_KEY = os.environ["API_KEY"]
```
