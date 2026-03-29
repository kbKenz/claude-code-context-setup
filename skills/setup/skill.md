---
name: setup
description: Use when you have a completed project analysis (docs/project-profile.md) and want to generate tailored Claude Code configuration — CLAUDE.md, rules, agents, settings, scheduled tasks, and memory.
---

# Setup — Claude Code Configuration Scaffold

Generate a complete, tailored `.claude/` configuration for the project based on analysis findings, best practices research, and user-approved decisions.

## Prerequisites

This skill expects these files to exist (produced by earlier phases):
- `docs/project-profile.md` — codebase analysis (from `analyze` skill)
- `docs/stack-best-practices.md` — researched best practices (from researcher agent)
- `docs/project-review.md` — gap analysis with user-accepted issues (from reviewer agent + interactive review)

If running standalone, read the project profile first. If no profile exists, tell the user to run `analyze` first.

## What Gets Generated

```dot
digraph setup {
    "Read context docs" [shape=box];
    "Read example templates" [shape=box];
    "Generate CLAUDE.md" [shape=box];
    "Generate rules" [shape=box];
    "Generate agents" [shape=box];
    "Generate settings.json" [shape=box];
    "Generate scheduled tasks" [shape=box];
    "Generate memory index" [shape=box];
    "Generate MIGRATION-PLAN.md" [shape=box];
    "Present summary" [shape=doublecircle];

    "Read context docs" -> "Read example templates";
    "Read example templates" -> "Generate CLAUDE.md";
    "Generate CLAUDE.md" -> "Generate rules";
    "Generate rules" -> "Generate agents";
    "Generate agents" -> "Generate settings.json";
    "Generate settings.json" -> "Generate scheduled tasks";
    "Generate scheduled tasks" -> "Generate memory index";
    "Generate memory index" -> "Generate MIGRATION-PLAN.md";
    "Generate MIGRATION-PLAN.md" -> "Present summary";
}
```

## Checklist

Create a task for each deliverable:

1. **CLAUDE.md** — project guide
2. **Rules** — `.claude/rules/*.md`
3. **Agents** — `.claude/agents/*.md`
4. **Settings** — `.claude/settings.json`
5. **Scheduled tasks** — `.claude/scheduled-tasks/*/SKILL.md`
6. **Memory** — `.claude/memory/MEMORY.md`
7. **Migration plan** — `MIGRATION-PLAN.md`

## How to Generate Each Deliverable

### 1. CLAUDE.md

Read the example template from the plugin's `examples/CLAUDE.md`. Customize every section based on the project profile:

**Sections to include:**
- **Project description** — from project-profile.md summary
- **Quick start** — detected from package files, Makefiles, scripts, README
- **Build & validation commands** — detected test runner, linter, type checker
- **Code style** — observed conventions from the codebase
- **Architecture** — folder structure, layer responsibilities, data flows (from analysis)
- **Testing** — detected framework, conventions, markers, how to run
- **Workflow** — `Explore → Plan → Code → Test → Commit`
- **Safety & permissions** — based on stack (e.g., tenant isolation for multi-tenant, PII rules for user data)
- **Important notes** — project-specific gotchas from the review

**Critical:** Every command must be verified as actually working in this project. Don't include `ruff check .` if the project doesn't use ruff.

### 2. Rules (`.claude/rules/`)

Read example templates from `examples/rules/`. Generate rules based on:

| Rule | Generate when | `paths:` pattern |
|------|--------------|-----------------|
| `security.md` | Always (even minimal) | Source file patterns for this stack |
| `architecture.md` | Project has clear layer separation | View/controller/service patterns |
| `conventions.md` | Always | All source files |
| `testing.md` | Test suite detected | Test file patterns |
| `anti-patterns.md` | Accepted issues exist | All source files |

**Additional domain rules** — generate based on what the analysis found:
- `database.md` if complex DB patterns detected
- `api.md` if API layer has specific conventions
- `realtime.md` if WebSocket/streaming detected
- `[framework].md` for framework-specific rules

**Each rule must have:**
```yaml
---
paths:
  - "glob/pattern/for/autoload"
last_updated: [today's date]
---
```

**Content guidelines:**
- Use WRONG/CORRECT code examples from the actual codebase patterns
- Keep rules concise — bullets over prose
- Reference other rules to avoid duplication (e.g., "Security anti-patterns — see security.md")

### 3. Agents (`.claude/agents/`)

Generate agents from the agent design session (Phase 7 of init). Read example templates from `examples/agents/` for structure.

**Always generate:**
- `code-reviewer.md` — universal code review agent

**Conditionally generate based on project profile:**
- `security-auditor.md` — if auth, user data, or multi-tenancy detected
- `test-reviewer.md` — if test suite detected
- `database-reviewer.md` — if database layer detected

**Custom agents from design session:**
- Generate with the purpose, tools, model, and checks discussed with the user

**Each agent must have:**
```yaml
---
name: agent-name
description: When to use this agent — triggering conditions
tools: ["Read", "Bash", "Grep", "Glob"]
model: sonnet  # or inherit
---
```

**Content structure:**
- Context section (project-specific: framework, auth method, DB type)
- Review triggers (which files/patterns trigger this review)
- Audit checklist (categorized as Critical / High / Medium)
- Anti-patterns to flag (with WRONG/CORRECT code examples)
- Output format (structured: Critical / High / Info + file:line refs + verdict)

### 4. Settings (`.claude/settings.json`)

Read `examples/settings.json` for structure. Generate based on detected tooling:

```json
{
  "permissions": {
    "allow": [],
    "deny": []
  },
  "hooks": {
    "PreToolUse": [],
    "PostToolUse": []
  }
}
```

**Permissions allow list** — detect and include:
- Test runner: `Bash(pytest:*)`, `Bash(npm test:*)`, `Bash(go test:*)`, etc.
- Linter: `Bash(ruff:*)`, `Bash(eslint:*)`, etc.
- Formatter: `Bash(black:*)`, `Bash(prettier:*)`, etc.
- Type checker: `Bash(mypy:*)`, `Bash(tsc:*)`, etc.
- Package manager: `Bash(pip:*)`, `Bash(npm:*)`, `Bash(cargo:*)`, etc.
- Build tools: `Bash(make:*)`, detected scripts
- Git & GitHub: `Bash(git:*)`, `Bash(gh:*)`

**Permissions deny list** — always include:
- `Read(.env)`, `Read(.env.*)`
- `Bash(gh pr merge*)` (safety — require explicit approval)

**Hooks — PreToolUse:**
- Pre-push lint check (if linter detected):
  ```json
  {
    "matcher": "Bash",
    "hooks": [{
      "type": "command",
      "command": "bash -c 'if echo \"$CLAUDE_BASH_COMMAND\" | grep -qE \"^git push\"; then [DETECTED_LINTER] 2>&1 | tail -5; EXIT=$?; if [ $EXIT -ne 0 ]; then echo \"BLOCKED: lint failures.\" >&2; exit 1; fi; fi'"
    }]
  }
  ```

**Hooks — PostToolUse:**
- Auto-format on save (if formatter detected)
- Auto-type-check on save (if type checker detected)
- Commit reminder (threshold: 3+ uncommitted files)
- Auto-run tests on test file edit (if test runner detected)

### 5. Scheduled Tasks (`.claude/scheduled-tasks/`)

Read example templates from `examples/scheduled-tasks/`. Generate:

**Always generate:**
- `code-quality-audit/SKILL.md` — daily code quality scan
- `verification-loop/SKILL.md` — hourly lint + test + type check

**Conditionally generate:**
- `security-audit/SKILL.md` — if auth, user data, or secrets detected

**Each scheduled task:**
```yaml
---
name: task-name
description: Frequency and purpose
---
```

Customize check items based on the detected stack:
- Use the project's actual linter/test runner/type checker commands
- Include project-specific checks from accepted review issues
- Always end with: "Do NOT attempt to fix anything — report only."

### 6. Memory (`.claude/memory/MEMORY.md`)

Create an empty memory index:

```markdown
# Memory Index
```

### 7. Migration Plan (`MIGRATION-PLAN.md`)

Generate from accepted issues in `docs/project-review.md`. Two categories:

**Code Hygiene** — small fixes, single-PR scope:
```markdown
- [ ] [ID] Title
      **Why:** Description
      **Effort:** Small/Medium | **Scope:** Single PR
      **Reference:** docs/stack-best-practices.md#section
```

**Architectural Migrations** — library swaps, pattern changes, multi-PR:
```markdown
- [ ] [ID] Title
      **Why:** User approved — reasoning
      **Effort:** Large/X-Large | **Scope:** Multi-PR
      **Migration steps:**
        1. Step one
        2. Step two
        ...
      **Breaking changes:** What would break
      **Rollback:** How to revert
```

Group by priority: Critical → High → Medium → Low.

## After All Deliverables

Present a summary:

```
Setup complete. Here's what was generated:

- CLAUDE.md (X lines)
- .claude/rules/ (N rule files)
- .claude/agents/ (N agent files)
- .claude/settings.json (permissions + hooks)
- .claude/scheduled-tasks/ (N tasks)
- .claude/memory/MEMORY.md (empty index)
- MIGRATION-PLAN.md (X issues: Y critical, Z high)

Next steps:
1. Review the generated files — especially CLAUDE.md and settings.json
2. Commit: git add .claude/ CLAUDE.md MIGRATION-PLAN.md && git commit -m "chore: add Claude Code context configuration"
3. Start working through MIGRATION-PLAN.md at your own pace
```
