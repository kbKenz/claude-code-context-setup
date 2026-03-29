# claude-code-context-setup

A Claude Code plugin that sets up comprehensive context management for any project. Instead of copying generic templates, it analyzes your codebase, researches current best practices, identifies gaps, and generates tailored configuration — all through interactive conversation.

## What You Get

After running this plugin on your project:

```
your-project/
├── CLAUDE.md                          # Tailored project guide
├── MIGRATION-PLAN.md                  # Prioritized improvement roadmap
├── .claude/
│   ├── settings.json                  # Permissions & hooks (auto-format, pre-push lint)
│   ├── rules/                         # Auto-loaded contextual rules
│   │   ├── security.md                # Auth, secrets, input validation
│   │   ├── architecture.md            # Layer responsibilities
│   │   ├── conventions.md             # Naming, imports, logging
│   │   ├── testing.md                 # Test framework conventions
│   │   └── anti-patterns.md           # Project-specific "don't do this"
│   ├── agents/                        # Custom review agents
│   │   ├── code-reviewer.md           # Universal code review
│   │   ├── security-auditor.md        # Security checks
│   │   ├── test-reviewer.md           # Test quality
│   │   └── database-reviewer.md       # Query & schema review
│   ├── scheduled-tasks/               # Recurring audits
│   │   ├── code-quality-audit/
│   │   ├── security-audit/
│   │   └── verification-loop/
│   └── memory/
│       └── MEMORY.md                  # Empty index, ready to use
└── docs/
    ├── project-profile.md             # Codebase analysis (reference)
    ├── stack-best-practices.md        # Researched best practices
    └── project-review.md              # Gap analysis with your decisions
```

Everything is tailored to your project. A Django+PostgreSQL project gets RLS rules and a database-reviewer. A Next.js project gets component-pattern rules and a frontend-reviewer. A CLI tool gets none of that but gets dependency-audit rules.

## Installation

Add this plugin to your Claude Code setup:

```bash
# Via Claude Code CLI
claude plugins add github:YOUR_USERNAME/claude-code-context-setup
```

Or add to your `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "context-setup@YOUR_USERNAME": true
  }
}
```

## Usage

### Full Setup (recommended)

```
/init
```

Runs the complete flow:

1. **Codebase scan** — deep analysis of your project structure, stack, patterns
2. **Best practices research** — searches the web for current recommendations for your stack
3. **Gap analysis** — compares your project against best practices
4. **Interactive review** — walk through each issue, accept/dismiss/research more
5. **Agent design** — interactively design custom review agents for your project
6. **Setup scaffold** — generates all `.claude/` configuration
7. **Migration plan** — prioritized roadmap of improvements

### Analysis Only

```
/analyze
```

Just the 9-area interactive architecture analysis. Produces `docs/project-profile.md` without generating any configuration. Useful for:
- Understanding a new codebase
- Creating a reference doc for your project
- Running before a major refactor

### Setup Only

```
/setup
```

Generates configuration from existing analysis docs. Requires `docs/project-profile.md` to exist. Useful when you've already run `/analyze` and want to generate config later.

## How It Works

### Phase 1: Codebase Deep Scan

The **scanner** agent explores 9 areas of your project:

1. Project structure
2. Tech stack & dependencies
3. Data layer
4. API layer
5. Business logic
6. Security
7. Testing
8. Infrastructure
9. Code quality

For each area, findings are presented conversationally. You provide context ("we did it this way because..."), which gets recorded in the project profile.

### Phase 2: Best Practices Research

The **researcher** agent takes the project profile and searches the web for current best practices, conventions, and recommendations for every detected technology.

### Phase 3: Gap Analysis

The **reviewer** agent compares your project against best practices and produces a list of issues with severity, evidence, and recommendations.

### Phase 4: Interactive Review

Each issue is presented one at a time:

```
[SEC-01] No input validation on API endpoints
Severity: Critical | Area: Security | Type: Code Hygiene

Your API views accept request data without validation.

Recommendation: Add serializer validation to all write endpoints.

→ (a) Accept  (b) Dismiss  (c) Research more  (d) Modify
```

"Research more" spawns the researcher agent to dig deeper on that specific topic.

### Phase 5: Agent Design

Based on findings, the skill proposes custom agents and discusses each one:
- Purpose and trigger conditions
- Model selection
- Specific checks to perform

You approve, modify, or add agents.

### Phase 6: Configuration Generation

All accepted decisions feed into tailored configuration files.

### Phase 7: Migration Plan

Accepted issues become a prioritized migration plan with two categories:
- **Code hygiene** — small fixes, single-PR scope
- **Architectural migrations** — library swaps, pattern changes with step-by-step breakdown, breaking changes, and rollback strategies

## Philosophy

- **Research first, propose second** — never generate config without understanding the project
- **Interactive over automated** — every significant decision goes through you
- **Opinionated but adaptable** — strong defaults from proven patterns, customized per project
- **Migration as first-class output** — not just config, but a roadmap for improvement

## Examples Directory

The `examples/` directory contains opinionated templates based on battle-tested patterns. Browse them to understand what gets generated, or cherry-pick pieces manually.

## License

MIT
