# CLAUDE.md

<!-- This is an example template. The setup skill customizes every section based on the project analysis. -->

# Project: [Project Name]

[2-3 sentence description — what it does, who uses it, core technologies.]

## Quick Start

```bash
# [Detected setup commands — e.g., npm install, pip install -r requirements.txt]
```

## Build & Validation

```bash
# [Detected test command]         # Run tests
# [Detected lint command]         # Check lint
# [Detected type check command]   # Type checking
```

Run all three before committing.

## Commands

```bash
# [Dev server command]                  # Start dev server
# [Test commands — all, specific, etc.]
# [Lint/format commands]
# [Migration commands if applicable]
# [Other project-specific commands]
```

## Code Style

- [Language and version]
- [Framework and version]
- [Key conventions: where logic lives, naming patterns, type requirements]
- Response format: `{"data": ..., "meta": {...}}`
- Error format: `{"error": "code", "message": "...", "details": {...}}`

## Architecture

```
[Detected folder structure — top 2-3 levels]
```

**Key data flows:**
- [Primary flow: e.g., Request → Auth → Controller → Service → Database → Response]
- [Secondary flows: e.g., background jobs, event processing, real-time]

## Testing

- Tests live in [detected test locations]
- [Detected test framework] with [detected coverage tool]
- Use [detected markers/tags] for test categorization
- [Project-specific test patterns]

## Workflow

1. **EXPLORE**: Read files and understand current implementation before writing code.
2. **PLAN**: Propose a plan. For complex tasks, break into discrete units first.
3. **CODE**: Implement ONE incremental piece.
4. **TEST**: Run tests. For API/UI changes, also verify end-to-end.
5. **COMMIT**: Descriptive commit message. Each commit must leave the codebase deployable.

## Safety & Permissions

- [Stack-specific security rules — e.g., tenant isolation, PII, auth]
- Never log sensitive data (PII, tokens, secrets)
- Never bypass authentication without explicit approval
- Validate at system boundaries; trust internal code

## Important Notes

- [Project-specific gotchas from the analysis and review]
- [Critical patterns that must not be broken]
- [Deprecated patterns to avoid]
