---
name: code-quality-audit
description: Daily code quality audit — architecture violations, maintainability, conventions, debug leftovers, and readability
---

<!-- Customize: replace paths, commands, and checks with project-specific values. -->

Run a code quality audit on the project.

Focus on files changed in the last 24 hours. If no files changed, scan 5 random source files.

## Checks

### 1. Architecture Violations
- Controllers/views must be thin (<50 lines). Flag any with business logic.
- Validation layer (serializers/schemas) must not have side effects.

### 2. Missing Type Hints
- Flag functions missing return type annotations or parameter type hints.

### 3. Unsafe Error Logging
- Find exception logging that could leak sensitive data from request payloads.
- Should use specific fields, not `str(e)` or `repr(e)`.

### 4. Naming Convention Drift
- Classes: PascalCase. Functions: snake_case/camelCase. Constants: UPPER_SNAKE.
- Flag violations in changed files.

### 5. Dead Code
- Unused imports in changed files.
- Functions defined but never called within the same module.

### 6. Debug Leftovers
- Search for `print(`, `debugger`, `console.log` (in production code), `breakpoint()`, `pdb`.
- These must never be in committed production code.

### 7. TODO/FIXME in Critical Code
- Flag `TODO`, `FIXME`, `HACK`, `XXX` comments in service/middleware files.

## Output Format

For each category: report file:line with a one-line description.
End with: X issues across Y files. Do NOT attempt to fix anything — report only.
