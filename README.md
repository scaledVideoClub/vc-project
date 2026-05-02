# vc-project — Scaled Video Club: Global Documentation

This repository contains no code.
It is the single source of truth for all global decisions, templates, and context across the 7-stage project.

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
| 7 — Python+React | API-first, OpenAPI spec | TDD + E2E, CI blocking | Automated linting + CR | Full story mapping |

### Why this matters

If you are reviewing code or specs for a given stage, apply only the practices
defined for that stage. Suggesting TDD for Stage 1 or skipping a test plan for
Stage 6 are both errors — one anachronistic, one regressive.

When in doubt: check this table, then read the `## Development Strategy` section
in the stage's own README.

*Organization: https://github.com/scaledVideoClub*
