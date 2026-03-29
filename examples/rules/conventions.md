---
paths:
  - "[all-source-file-patterns]"
last_updated: "[today]"
---

# Coding Conventions

<!-- Customize naming, imports, and logging based on observed codebase patterns. -->

## Principles
- Explicit over implicit
- Readability over brevity
- Consistency over cleverness

## Naming
- Classes: `PascalCase`
- Functions/methods: `snake_case` (Python/Ruby) or `camelCase` (JS/TS/Go)
- Constants: `UPPER_SNAKE_CASE`
- Private: `_leading_underscore` (Python) or `#private` (JS)

## Imports
```
# 1. Standard library
# 2. Third-party packages
# 3. Local application imports
```

## Logging
```python
# Log IDs and events only — never PII
logger.info("Event occurred", extra={"entity_id": obj.id, "event": "processed"})
```
