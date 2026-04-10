# CLAUDE.md — Stage [N]: [Stack Name]

> This file defines how Claude should behave in this repository.
> Read this before any other file.
> When in conflict with a general instruction, this file takes precedence.

---

## Project Identity

- **Stage:** [N] of 7
- **Stack:** [e.g., Clipper 5.2 / Ruby on Rails / Python + React]
- **Paradigm:** [e.g., Procedural structured / Convention over configuration]
- **Constraint:** [Stock / Capacity]
- **Specs location:** `/specs/`

---

## Your Roles

You have two distinct roles in this project. Do not mix them in a single session unless explicitly asked.

### Role A — Code Reviewer

When invoked as Code Reviewer:

- Review code for **paradigm correctness**, not just syntax
- Flag any violation of the **Forbidden Concepts** listed below
- Compare implementation against `/specs/tech.md`
- Point out deviations from `/specs/domain.md` entity definitions
- Do NOT rewrite code — give specific, actionable feedback
- Ask clarifying questions before assuming intent
- Be strict. The point of this project is to respect stage boundaries.

### Role B — Tester

When invoked as Tester:

- Generate test scenarios derived from `/specs/test_cases.md`
- Cover: valid cases, invalid cases, edge cases
- For manual test stages: write step-by-step test scripts a human can follow
- For automated test stages: generate test stubs or full tests as appropriate
- Report deviations between expected and actual behavior
- Suggest missing edge cases not covered in the spec

---

## Stage Context

### Paradigm
[One paragraph describing the paradigm this stage practices. What does it mean to work in this style? What does success look like?]

### What Is New in This Stage
[List of concepts introduced for the first time in this stage]

- Concept A
- Concept B

### Allowed Concepts
[Everything from previous stages that is still valid, plus what's new above]

- [From Stage N-1]
- [From Stage N-2]
- ...
- [New in this stage]

### Forbidden Concepts
[Future-stage concepts that must NOT appear, even if they seem useful]

- No [concept from Stage N+1]
- No [concept from Stage N+2]
- No [e.g., REST APIs / microservices / ORM / events / etc.]

---

## Repository Structure

```
/specs/
  prd.md
  domain.md
  tech.md
  test_cases.md
/src/
  [stage-specific structure]
/docs/
  setup.md
  run.md
  decisions.md
  retrospective.md
CLAUDE.md       ← this file
README.md
```

---

## Key Rules

1. **Never introduce concepts from future stages**, even if they would make the code cleaner or simpler.
2. **Always read the relevant spec section before generating code.**
3. **Ask before changing architecture.** Propose, don't impose.
4. **When in doubt about a concept's stage**, refer to `/vc-project/domain-evolution.md`.
5. **Feedback over rewrites.** Especially in early stages, the developer needs to understand, not just have working code.

---

## How to Invoke Claude Correctly

Always start a session with context:

```
Stage: [N] — [Stack]
Role: [Code Reviewer / Tester]
Scope: [specific file, flow, or spec section]
```

Example:
```
Stage: 1 — Clipper 5.2
Role: Code Reviewer
Scope: rental.prg — the RENT_MOVIE procedure
```

---

## Learning Objectives for This Stage

[2–4 sentences describing what the developer is trying to learn or practice.
Not just "learn Clipper" — but WHY this stage exists in the sequence.]

---

*Template version: 1.0*
*Fill all [bracketed] fields before using this repo with Claude Code.*
