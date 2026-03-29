---
name: analyze
description: Use when you need to understand a codebase's architecture before making changes, setting up Claude Code context, or onboarding to a new project. Interactive 9-area analysis with findings saved to docs/project-profile.md.
---

# Analyze — Interactive Architecture Analysis

Explore a codebase area by area, present findings conversationally, and build a complete project profile. Can run standalone or as part of the `init` flow.

## Overview

Dispatch the **scanner** agent for each area, present findings to the user, get their context ("we did it this way because..."), then move on. The result is `docs/project-profile.md` — a comprehensive, user-validated profile of the project.

## Checklist

You MUST create a task for each area and complete them in order:

1. **Project structure** — folder organization, separation of concerns, monorepo vs single-app
2. **Tech stack & dependencies** — library choices, version currency, redundancies, deprecated packages
3. **Data layer** — models, ORM usage, database patterns, migrations, query patterns
4. **API layer** — endpoints, serialization, validation, error handling, versioning
5. **Business logic** — where it lives, service patterns, coupling between layers
6. **Security** — auth, permissions, input validation, secrets management, vulnerability surface
7. **Testing** — coverage, patterns, test infrastructure, CI integration
8. **Infrastructure** — deployment, CI/CD, environment config, containerization
9. **Code quality** — linting, formatting, type checking, existing tooling setup

## Process Flow

```dot
digraph analyze {
    "Start" [shape=doublecircle];
    "Dispatch scanner for area N" [shape=box];
    "Present findings to user" [shape=box];
    "User provides context" [shape=box];
    "Note user context" [shape=box];
    "More areas?" [shape=diamond];
    "Write project-profile.md" [shape=box];
    "Done" [shape=doublecircle];

    "Start" -> "Dispatch scanner for area N";
    "Dispatch scanner for area N" -> "Present findings to user";
    "Present findings to user" -> "User provides context";
    "User provides context" -> "Note user context";
    "Note user context" -> "More areas?";
    "More areas?" -> "Dispatch scanner for area N" [label="yes"];
    "More areas?" -> "Write project-profile.md" [label="no"];
    "Write project-profile.md" -> "Done";
}
```

## Per-Area Behavior

For each of the 9 areas:

### 1. Dispatch Scanner Agent

Use the Agent tool to dispatch the `scanner` agent:

```
Agent:
  subagent_type: scanner
  prompt: |
    Explore the [AREA NAME] of this project.
    Focus on: [area-specific focus items from the checklist]
    Working directory: [current project root]
    Return structured findings as per your output format.
```

### 2. Present Findings

Present the scanner's findings conversationally — not as a dump of raw output. Summarize the key points, highlight anything interesting or concerning, and ask for the user's reaction:

> "Here's what I found about your **data layer**:
>
> You're using Django ORM with 34 models across 6 apps. Migrations look clean — 127 total, no squashed. I noticed you're using raw SQL in 3 service files for complex aggregations.
>
> A few things stood out:
> - **Strengths:** Good use of `select_related` in most views, consistent UUID primary keys
> - **Concerns:** No database indexes on `status` fields that are frequently filtered, N+1 patterns in 2 list views
>
> Does this match your understanding? Anything I should know about why certain decisions were made?"

### 3. Note User Context

The user may provide context like:
- "We use raw SQL there because the ORM can't handle that aggregation"
- "The N+1 is fine — those tables have <100 rows"
- "We're planning to migrate to SQLAlchemy next quarter"

Note these in the project profile. They are critical context that prevents the reviewer from flagging intentional decisions as issues.

### 4. Mark Area Complete

Update the task status and move to the next area.

## Skipping Areas

If the project clearly doesn't have a certain area (e.g., no API layer for a CLI tool, no data layer for a static site), note it as "N/A" and move on. Don't force analysis where it doesn't apply.

Ask the user: "This project doesn't seem to have a [traditional API layer]. Should I skip this area or is there something I'm missing?"

## Output: project-profile.md

After all 9 areas are complete, compile findings into `docs/project-profile.md`:

```markdown
# Project Profile

Generated: [date]
Project: [name from package.json/pyproject.toml/etc or directory name]

## Summary
[3-5 sentence overview: what this project is, main technologies, team size if detectable]

## 1. Project Structure
### Findings
[Scanner findings]
### User Context
[Anything the user clarified]

## 2. Tech Stack & Dependencies
### Findings
[Scanner findings — include exact versions]
### User Context
[User clarifications]

...

## 9. Code Quality
### Findings
[Scanner findings]
### User Context
[User clarifications]

---

## Intentional Decisions
[List of things the user explicitly said were intentional choices, with reasoning.
These should NOT be flagged as issues by the reviewer.]

## Known Limitations
[Things the user acknowledged as problems they're aware of]
```

## Standalone Mode

When run without `init`, the analysis still produces `docs/project-profile.md`. Inform the user:

> "Analysis complete. Project profile saved to `docs/project-profile.md`.
>
> To continue with a full Claude Code setup, run the `init` skill which will use this profile to research best practices and generate your configuration."

## Important

- **One area at a time.** Never batch multiple areas into one scanner dispatch.
- **Always wait for user response.** Don't auto-advance to the next area.
- **Capture user context faithfully.** Their "why" matters as much as the scanner's "what."
- **Don't make recommendations.** The analyze skill finds facts. Recommendations come from the reviewer agent in a later phase.
