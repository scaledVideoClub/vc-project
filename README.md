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

*Organization: https://github.com/scaledVideoClub*
