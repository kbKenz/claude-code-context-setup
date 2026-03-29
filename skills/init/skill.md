---
name: init
description: Use when setting up Claude Code context management for a project — generates CLAUDE.md, rules, agents, hooks, scheduled tasks, and a migration plan through interactive analysis and web research.
---

# Init — Claude Code Context Setup Orchestrator

Set up comprehensive Claude Code context for any project. Analyzes the codebase, researches best practices, identifies gaps, designs custom agents, and generates tailored configuration — all interactively.

<HARD-GATE>
Do NOT skip phases or auto-advance. Every phase requires user interaction. The value of this skill is in the conversation, not just the output files.
</HARD-GATE>

## Full Flow

```dot
digraph init {
    rankdir=TB;

    "Phase 1: Check existing setup" [shape=box];
    "Phase 2: Analyze codebase" [shape=box];
    "Phase 3: Research best practices" [shape=box];
    "Phase 4: Gap analysis" [shape=box];
    "Phase 5: Interactive review" [shape=box];
    "Phase 6: Agent design session" [shape=box];
    "Phase 7: Scaffold setup" [shape=box];
    "Phase 8: Final verification" [shape=doublecircle];

    "Phase 1: Check existing setup" -> "Phase 2: Analyze codebase";
    "Phase 2: Analyze codebase" -> "Phase 3: Research best practices";
    "Phase 3: Research best practices" -> "Phase 4: Gap analysis";
    "Phase 4: Gap analysis" -> "Phase 5: Interactive review";
    "Phase 5: Interactive review" -> "Phase 6: Agent design session";
    "Phase 6: Agent design session" -> "Phase 7: Scaffold setup";
    "Phase 7: Scaffold setup" -> "Phase 8: Final verification";
}
```

## Phase 1: Check Existing Setup

Before anything else, check if `.claude/` already exists in the project:

```
Glob: .claude/**/*
```

**If `.claude/` exists:**
> "This project already has a Claude Code configuration with [list what exists: CLAUDE.md, N rules, N agents, etc.].
>
> How would you like to proceed?
> (a) **Audit & enhance** — analyze the codebase and improve the existing setup
> (b) **Start fresh** — remove existing config and generate from scratch
> (c) **Cancel** — keep everything as-is"

**If `.claude/` does not exist:**
Proceed to Phase 2.

**If CLAUDE.md exists at project root (but no .claude/ directory):**
> "Found an existing CLAUDE.md but no .claude/ directory. I'll use the CLAUDE.md as additional context during analysis and generate the full setup around it."

## Phase 2: Analyze Codebase (Interactive)

Invoke the **analyze** skill. This runs the full 9-area interactive analysis, producing `docs/project-profile.md`.

```
Skill: analyze
```

**Wait for analyze to complete before proceeding.** The user will go through all 9 areas interactively.

## Phase 3: Research Best Practices

Dispatch the **researcher** agent in the background with the project profile:

```
Agent:
  subagent_type: researcher
  prompt: |
    Read docs/project-profile.md and research current best practices for every
    technology detected. Write your findings to docs/stack-best-practices.md.
    Follow your output format exactly.
```

While the researcher works, inform the user:

> "Researching current best practices for your stack. This may take a minute..."

When complete, present a brief summary:

> "Research complete. Found best practices for [Django 5.1, PostgreSQL 16, pytest, ruff, ...]. Key highlights:
> - [Notable finding 1]
> - [Notable finding 2]
>
> Full report saved to `docs/stack-best-practices.md`. Moving to gap analysis."

## Phase 4: Gap Analysis

Dispatch the **reviewer** agent:

```
Agent:
  subagent_type: reviewer
  prompt: |
    Read docs/project-profile.md and docs/stack-best-practices.md.
    Compare the project against best practices and identify all gaps.
    Write findings to docs/project-review.md.
    Follow your output format exactly.
```

When complete, present the summary:

> "Found **X issues**: Y critical, Z high, W medium, V low.
> Let's go through them together."

## Phase 5: Interactive Review

Walk through `docs/project-review.md` one issue at a time. Present each issue and wait for the user's decision.

```dot
digraph review {
    "Read next issue" [shape=box];
    "Present to user" [shape=box];
    "User decides" [shape=diamond];
    "Mark accepted" [shape=box];
    "Mark dismissed" [shape=box];
    "Dispatch researcher" [shape=box];
    "Present research" [shape=box];
    "User modifies" [shape=box];
    "More issues?" [shape=diamond];
    "Update project-review.md" [shape=box];

    "Read next issue" -> "Present to user";
    "Present to user" -> "User decides";
    "User decides" -> "Mark accepted" [label="accept"];
    "User decides" -> "Mark dismissed" [label="dismiss"];
    "User decides" -> "Dispatch researcher" [label="research more"];
    "User decides" -> "User modifies" [label="modify"];
    "Dispatch researcher" -> "Present research";
    "Present research" -> "User decides";
    "User modifies" -> "Mark accepted";
    "Mark accepted" -> "More issues?";
    "Mark dismissed" -> "More issues?";
    "More issues?" -> "Read next issue" [label="yes"];
    "More issues?" -> "Update project-review.md" [label="no"];
}
```

**Issue presentation format:**

```
[SEC-01] No input validation on API endpoints
Severity: Critical | Area: Security | Type: Code Hygiene

Your API views accept request data without validation. Django REST Framework
has built-in serializer validation that you're not using consistently.

Recommendation: Add serializer validation to all write endpoints.

→ (a) Accept  (b) Dismiss  (c) Research more  (d) Modify
```

**For "Research more":**

Dispatch the researcher agent on that specific topic:

```
Agent:
  subagent_type: researcher
  prompt: |
    Research this specific topic in depth:
    [Issue title and description]

    The project uses: [relevant tech from profile]

    Find: current best practices, alternative approaches, migration guides,
    and any gotchas specific to this technology.

    Return findings inline (do not write to a file).
```

Present findings and re-ask the user.

**After all issues reviewed:**

Update `docs/project-review.md` to mark each issue as `ACCEPTED`, `DISMISSED`, or `MODIFIED`. Count:

> "Review complete. Accepted **X** issues (Y critical, Z high). Dismissed W.
> These will inform your Claude Code setup and migration plan."

## Phase 6: Agent Design Session

Based on analysis findings and accepted issues, propose custom subagents for the project.

**Always propose:**
- `code-reviewer` — universal, every project benefits

**Conditionally propose:**
- `security-auditor` — "Your project handles user authentication and stores personal data. A security auditor agent would catch tenant isolation bugs and PII leaks."
- `test-reviewer` — "You have 47 test files. A test reviewer would catch coverage gaps and mock quality issues."
- `database-reviewer` — "You have complex PostgreSQL queries with RLS. A database reviewer would catch N+1 patterns and migration issues."

**For each proposed agent, discuss:**

1. **Purpose:** What does this agent check?
2. **Trigger:** When should it run? (which files trigger it)
3. **Model:** `sonnet` for heavy analysis, `inherit` for lighter checks
4. **Tools:** What tools does it need?
5. **Key checks:** What specific things should it look for? (informed by accepted issues)

> "I'd suggest a **security-auditor** agent for your project. Here's what I'm thinking:
>
> - **Purpose:** Checks for auth bypass, input validation, secrets exposure
> - **Trigger:** When views, services, middleware, or auth files change
> - **Key checks:** [list from accepted security issues]
>
> Sound right? Want to adjust anything or add specific checks?"

**Let the user:**
- Approve, modify, or remove proposed agents
- Add new agents the skill didn't propose
- Adjust tools, model, or specific checks for any agent

**Record all decisions for the setup phase.**

After the agent design session:

> "Agent design complete. We'll generate N agents: [list names].
>
> Ready to scaffold your Claude Code setup?"

Wait for confirmation before proceeding.

## Phase 7: Scaffold Setup

Invoke the **setup** skill to generate all deliverables:

```
Skill: setup
```

The setup skill reads all context docs and generates:
1. `CLAUDE.md`
2. `.claude/rules/`
3. `.claude/agents/`
4. `.claude/settings.json`
5. `.claude/scheduled-tasks/`
6. `.claude/memory/MEMORY.md`
7. `MIGRATION-PLAN.md`

## Phase 8: Final Verification

After setup completes, verify everything was created:

```
Glob: .claude/**/*
```

Present the final summary:

```
Claude Code context setup complete!

Created:
  CLAUDE.md                           — Project guide (X lines)
  .claude/rules/                      — N rule files
  .claude/agents/                     — N agent definitions
  .claude/settings.json               — Permissions & hooks
  .claude/scheduled-tasks/            — N recurring audits
  .claude/memory/MEMORY.md            — Empty memory index
  MIGRATION-PLAN.md                   — X issues to address

Reference docs (keep or delete):
  docs/project-profile.md             — Codebase analysis
  docs/stack-best-practices.md        — Researched best practices
  docs/project-review.md              — Gap analysis (with your decisions)

Next steps:
1. Review the generated files — especially CLAUDE.md and settings.json
2. Commit everything:
   git add .claude/ CLAUDE.md MIGRATION-PLAN.md docs/
   git commit -m "chore: add Claude Code context configuration"
3. Start working through MIGRATION-PLAN.md at your own pace
4. The memory system is empty — it'll build up as you work with Claude Code
```

## Important Constraints

- **Never skip the interactive review.** The whole point is the user validates every issue.
- **Never auto-generate agents without the design session.** Agents must be discussed and approved.
- **Never proceed without user confirmation between phases.** Each phase transition is a checkpoint.
- **Always save intermediate docs.** They serve as valuable reference even after setup is complete.
- **Respect user dismissals.** If they dismiss an issue, don't sneak it into the config anyway.
