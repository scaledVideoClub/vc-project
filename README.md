# vc-project — Scaled Video Club: Global Documentation

This repository contains no code.
It is the single source of truth for all global decisions, templates, and context across the 7-stage project.

##  Learning Objectives (Explicit)

Each stage targets specific skills beyond "learn technology X."

| Stage | Primary Learning Objectives |
|-------|----------------------------|
| 1 | Understand procedural flow without OOP scaffolding. Work within real constraints (no functions-as-objects, no events). |
| 2 | Event-driven thinking: what triggers what. Separating UI concerns from data without a framework forcing you. |
| 3 | Why separation of concerns matters. Practice explicit layering as a discipline, not a pattern imposed by a tool. |
| 4 | Manual memory and resource management. Understanding what higher-level languages abstract away. |
| 5 | Layered architecture in a typed, enterprise-style language. Services, repositories, unit testing discipline. |
| 6 | Convention over configuration. MVC. How Rails shapes decisions. Auth. Background jobs. |
| 7 | Distributed systems basics. REST API design. SPA/frontend architecture. Concurrency and state. Redis. |
| 8 | Consuming an existing REST API from mobile. Cross-platform UI constraints. Offline/online state management. UX design for small screens. No backend changes. |

---

## Contents

```
/
├── master-context.md          ← Start here. Always.
├── README.md                  ← This file
└── templates/
    ├── CLAUDE-template.md     ← Base for each repo's CLAUDE.md
    ├── prd-template.md        ← PRD structure
    ├── domain-template.md     ← Domain model structure
    ├── tech-template.md       ← Tech spec structure
    ├── test-cases-template.md ← Test case structure
    └── retrospective-template.md ← Post-stage reflection
```

---

## Stage Repositories

| Stage | Repo | Stack |
|-------|------|-------|
| 1 | [vc-stage1-clipper](https://github.com/scaledVideoClub/vc-stage1-clipper) | Clipper 5.2 |
| 2 | [vc-stage2-vb6](https://github.com/scaledVideoClub/vc-stage2-vb6) | Visual Basic 6 |
| 3 | [vc-stage3-delphi](https://github.com/scaledVideoClub/vc-stage3-delphi) | Delphi |
| 4 | [vc-stage4-cppbuilder](https://github.com/scaledVideoClub/vc-stage4-cppbuilder) | C++Builder |
| 5 | [vc-stage5-csharp](https://github.com/scaledVideoClub/vc-stage5-csharp) | C# WPF |
| 6 | [vc-stage6-rails](https://github.com/scaledVideoClub/vc-stage6-rails) | Ruby on Rails |
| 7 | [vc-stage7-python](https://github.com/scaledVideoClub/vc-stage7-python) | Python + React |
| 8 | [vc-stage8-mobile](https://github.com/scaledVideoClub/vc-stage8-mobile) |React Native |
---

## How to Use This Repo

1. Read `master-context.md` before starting or resuming any stage
2. Use templates in `/templates/` when creating a new stage repo
3. When in doubt about a domain concept, check `master-context.md` Section 5 (Domain Evolution)
4. Update `master-context.md` when global decisions change

---

## Jira

One project per stage: `vc1-clipper`, `vc2-vb6`, ..., `vc7-python`

Hierarchy: **Epic → Story → SubTask** | **Task** (infra, cross-cutting)

Process: Kanban (no sprints)

---

## Global Invariants

1. A user obtains access to a movie
2. That access has a defined lifecycle
3. A constraint is enforced (stock or capacity)

These must hold in every stage.

---

## Development Practice Progression

Each stage deliberately mirrors the development culture of its era.
This is intentional — do not apply modern practices to early stages.

The four key disciplines evolve incrementally across stages:

| Stage | Spec-Driven | Testing | Code Review | Docs & Jira |
|-------|------------|---------|-------------|-------------|
| 1 — Clipper | Prose notes before coding | Manual, after implementation | None | Physical notebook equivalent |
| 2 — VB6 | Written functional spec | Manual test plan, post-impl | Self-review checklist | Loose Jira, basic PRs |
| 3 — Delphi | Full spec, section sign-off | Manual, edge cases pre-defined | Claude CR skill (informal) | Jira linked to PRs |
| 4 — C++Builder | Spec + acceptance criteria | Unit tests alongside code | Claude CR, findings must be resolved | Full Jira hierarchy |
| 5 — C# WPF | Interface contracts in spec | TDD starts here | Claude CR blocking | PR template enforced |
| 6 — Rails | BDD acceptance scenarios | Full TDD, CI-gated | Claude Code CLI | Commit IDs in Jira |
| 7 — Python+React | API-first, OpenAPI spec | TDD + E2E, CI blocking, PACT provider tests | Automated linting + CR | Full story mapping |
| 8 — Mobile | API contract as spec (no backend changes) | Component tests + contract tests (Pact) + E2E on device | Claude Code CLI + linting | Full story mapping |

### Why this matters

If you are reviewing code or specs for a given stage, apply only the practices
defined for that stage. Suggesting TDD for Stage 1 or skipping a test plan for
Stage 6 are both errors — one anachronistic, one regressive.

When in doubt: check this table, then read the `## Development Strategy` section
in the stage's own README.

## Version Control Strategy

Git is used from Stage 1 onward as a modern concession — no VCS existed in the
Clipper era. Branch discipline evolves to reflect the tooling and culture of each stage.

| Stage | VCS real de la época | Strategy in this project |
|-------|---------------------|--------------------------|
| 1 — Clipper 5.2 | None (floppy disks) | Git as modern concession. Direct push to `main`. No branches. |
| 2 — Visual Basic 6 | SourceSafe (painful branching) | Direct push to `main`. No branches. |
| 3 — Delphi | CVS / early SVN | `dev` branch. Merge to `main` at feature completion. No PR. |
| 4 — C++Builder | SVN mainstream | Feature branches. Manual merge to `main` after self-review. |
| 5 — C# WPF | TFS / advanced SVN | Feature branches + PR required to merge to `main`. |
| 6 — Ruby on Rails | Git + GitHub flow | Feature branches + PR + CI must pass before merge. |
| 7 — Python + React | Git + GitHub flow (full) | Same as Stage 6, with PR template and automated linting enforced. |
| 8 — React native   | Git + GitHub flow (full) | Same as Stage 6, with PR template and automated linting enforced. |

**The rule:** `main` is always stable in every stage. How you get there changes.

*Organization: https://github.com/scaledVideoClub*
