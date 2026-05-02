# Scaled Video Club — Master Context

> This is the single source of truth for the entire project.
> All stage-level decisions must be consistent with this document.
> When in doubt, this document wins.

---

## 1. Project Overview

### Objective

Build a video rental system across 7 sequential stages, evolving across technologies and paradigms:

```
Procedural → Structured → Event-driven → Separation of concerns
→ Explicit control → Layered architecture → Web monolith → Distributed system
```

Physical rental → Digital access with capacity constraints

### Goals

This project has two equally important goals:

1. **Dev Skills** — Rebuild and deepen fluency across stacks, architectures, and paradigms. From DOS-era procedural to modern distributed systems. Special focus on Python, JavaScript/frontend concepts, and Ruby on Rails (production stacks used by the learner's teams).

2. **AI Skills** — Learn to work with Claude Code in a spec-driven workflow. Use AI as a controlled accelerator, not a replacement for thinking. Practice prompt discipline, context management, and AI-assisted code review and testing.

### Execution Model

- Work **one stage at a time**
- Fully complete a stage before starting the next
- Each stage has its own spec set, its own repo, its own Jira space
- Specs must be rewritten per stage — not copied
- No future-stage concepts allowed in any stage

---

## 2. GitHub Organization

**Org:** https://github.com/scaledVideoClub

| Repo | Purpose |
|------|---------|
| `vc-project` | Global docs, templates, master context. No code. |
| `vc-stage1-clipper` | Stage 1 — Clipper 5.2 |
| `vc-stage2-vb6` | Stage 2 — Visual Basic 6 |
| `vc-stage3-delphi` | Stage 3 — Delphi |
| `vc-stage4-cppbuilder` | Stage 4 — C++Builder |
| `vc-stage5-csharp` | Stage 5 — C# WPF |
| `vc-stage6-rails` | Stage 6 — Ruby on Rails |
| `vc-stage7-python` | Stage 7 — Python + React |
| `vc-stage8-mobile` | Stage 8 — React Native (or Flutter) |


### Branch Strategy

Branch discipline evolves across stages to reflect the tooling and practices of each era.
Git is used from Stage 1 onward as a modern concession — it would not have existed then.

| Stage | Strategy |
|-------|----------|
| 1 — Clipper | Direct push to `main`. No branches. |
| 2 — VB6 | Direct push to `main`. No branches. |
| 3 — Delphi | `dev` branch. Merge to `main` at feature completion. No PR. |
| 4 — C++Builder | Feature branches. Manual merge to `main` after self-review. |
| 5 — C# WPF | Feature branches + PR required to merge to `main`. |
| 6 — Rails | Feature branches + PR + CI must pass before merge. |
| 7 — Python+React | Same as Stage 6, with PR template and automated linting enforced. |
| 8 — React native | Same as Stage 6, with PR template and automated linting enforced. |

The rule `main` is always stable holds in all stages.
How you get there changes.

---

## 3. Stage Model

### Stages Overview

| Stage | Stack | Paradigm | Constraint | Environment |
|-------|-------|----------|-----------|-------------|
| 1 | Clipper 5.2 | Procedural structured + DOS UI | Stock | DOSBox (WSL) |
| 2 | Visual Basic 6 | Event-driven + GUI | Stock | Windows native |
| 3 | Delphi | Separation of concerns | Stock | Windows native |
| 4 | C++Builder / C++ | Explicit control | Stock | Windows native |
| 5 | C# WPF | Layered architecture | Stock | .NET / Windows |
| 6 | Ruby on Rails | Convention over configuration | Stock | Docker + WSL |
| 7 | Python + React | Distributed + concurrency | Capacity | Docker + WSL |
| 8 | React Native | Mobile / Cross-platform | Capacity | WSL + physical device / emulator |

### Stage Rules

Each stage is **self-contained** and defined by:
- PRD → what the system does
- Domain → entities and rules
- Tech Spec → how it is built
- Test Cases → how it is verified

**Allowed / Forbidden concepts are strictly enforced per stage.**
A concept that belongs to stage N must not appear in stage N-1, even if it seems natural.

#### Development Practice Progression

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
---

## 4. Core Invariants (All Stages)

These rules hold in every stage, regardless of technology:

1. A user obtains access to a movie
2. That access has a defined lifecycle (state machine or time-based)
3. A constraint is enforced (stock in stages 1–6, capacity in stage 7)

---

## 5. Domain Evolution

The domain grows incrementally. Each stage introduces new concepts.
Later stages do NOT redefine earlier ones — they extend them.

| Concept | First Appears | Notes |
|---------|---------------|-------|
| Stock (physical copies) | Stage 1 | Constraint for stages 1–6 |
| Rental | Stage 1 | Core lifecycle entity |
| Pricing | Stage 1 | Simple flat rate |
| Late fees | Stage 1 | Simple calculation |
| Customer | Stage 1 | Minimal: name, ID |
| Genre / Category | Stage 2 | Movie classification |
| Customer history | Stage 2 | Past rentals |
| Search by name/code | Stage 2 | Basic lookup |
| Copy management | Stage 2 | Multiple copies per movie |
| Listings with filters | Stage 3 | Genre, availability |
| Movie detail screen | Stage 3 | Full info view |
| Movie poster / cover image | Stage 4 | Binary/file storage |
| Rental tracking enhanced | Stage 4 | Status, overdue flags |
| Email notifications | Stage 5 | Return reminders, debt alerts |
| Account statement | Stage 5 | Customer balance/history |
| Customer vs Store user | Stage 6 | Auth, roles |
| Trailer (video embed) | Stage 6 | URL-based |
| Online notifications | Stage 6 | In-app |
| Payments | Stage 6 | Basic payment recording |
| Chat / Help | Stage 7 | Customer ↔ Store |
| Streaming link | Stage 7 | External URL, session-gated |
| Concurrent session limit | Stage 7 | Replaces stock constraint |
| Advanced search / filters | Stage 7 | Full-text, multi-criteria |
| Movie data enrichment via external API | Stage 6 | OMDb or similar; title, poster, genre auto-fill on creation |
| Extended metadata exploration (ratings, cast, etc.) | Stage 7 | Expand API usage; data available to FE via own API |
| Mobile UX / offline state | Stage 8 | Consume Stage 7 API from a mobile client |
| Cross-platform UI | Stage 8 | React Native or Flutter; same constraint as Stage 7 |

> **Rule:** When designing a stage, review this table.
> If a concept is not listed for that stage or earlier, it is forbidden.
> If you want to introduce something new, update this document first.

---

## 6. Spec Structure (Mandatory per Stage)

```
/specs/
  prd.md          — What the system does
  domain.md       — Entities, relationships, invariants
  tech.md         — How it is built
  test_cases.md   — Validation scenarios
```


### PRD Required Sections
1. Overview
2. Actors
3. Core Flows
4. Business Rules
5. Edge Cases
6. Constraints (stage-specific)

### Domain Model Required Sections
1. Entities (attributes, not implementation)
2. Relationships
3. State Transitions
4. Invariants

### Tech Spec Required Sections
1. Architecture style
2. Data storage
3. Key flows (step-by-step)
4. Validation rules
5. Error handling

> Behavior belongs in the Tech Spec, NOT the PRD.

---

## 7. Tooling & Infrastructure

### Development Environment

| Tool | Role |
|------|------|
| WSL2 | Primary dev environment for stages 6–7 |
| VSCode | Editor (all stages) |
| Docker | Mandatory for stages 6–7, optional for 5 |
| DOSBox | Stages 1 (via WSL or native Windows) |
| Claude Desktop App | Spec design, architecture, iteration |
| Claude Code CLI (WSL) | Code review, test generation, implementation help — stages 6–8 primarily |
| Expo CLI | Stage 8 — local mobile development and device/emulator runner |
| Android Emulator / iOS Simulator | Stage 8 — local testing targets |
| EAS CLI | Stage 8 — cloud builds and distribution |

### Claude Code Usage by Stage

| Stages | Primary Claude Interface | Use |
|--------|--------------------------|-----|
| 1–2 | Desktop App | Spec review, concept discussion |
| 3–5 | Desktop App + light CLI | Spec + targeted code questions |
| 6–8 | CLI in WSL (main) + Desktop App | Full workflow: specs, review, tests |

### Hosting (Web Stages)

| Stage | Local | Remote |
|-------|-------|--------|
| 6 (Rails) | Docker Compose | Fly.io or Render (free tier) |
| 7 (Python+React) | Docker Compose | Fly.io + managed Redis |
| 8 (Mobile) | Expo Go (device/emulator) | EAS Build (Expo) or TestFlight/Play Store internal |

### Docker Policy

- **Stage 6:** Rails app + PostgreSQL in Docker Compose. Required (Windows compatibility).
- **Stage 7:** Python/FastAPI + React + Redis + optional RabbitMQ in Docker Compose.
- **Stage 8:** No Docker. Mobile app runs via Expo CLI locally and connects to the Stage 7 API deployed remotely. No new backend infrastructure.
- Earlier stages: optional, not required.

---

## 8. Jira Structure

One **Jira project (space) per stage:**

```
vc1-clipper
vc2-vb6
vc3-delphi
vc4-cppbuilder
vc5-csharp
vc6-rails
vc7-python
vc8-mobile
```

### Hierarchy

```
Epic       → Main functional area (e.g., "Rental Flow", "Stock Management")
  Story    → Feature or user-facing functionality
    SubTask → Code-level task inside a story
Task       → Infrastructure, setup, or cross-cutting work (same level as Story)
```

### Naming Convention

- Epics: `[S1] Rental Flow`
- Stories: `[S1] Rent a movie`
- Tasks: `[S1] Setup DOSBox environment`

### Process

- **Kanban** (no sprints)
- Single developer — no assignee ceremony needed
- Each Story/Task links to a GH PR when complete
- No documentation tasks needed — docs are part of the DoD

---

## 9. Definition of Done

A stage is **done** when ALL of the following are true:

### Functional
- [ ] The system does what the PRD describes
- [ ] All core flows work end-to-end (demonstrable, not just assumed)
- [ ] All test cases in `test_cases.md` pass

### Technical
- [ ] Code is on `main` via at least one merged PR
- [ ] No known crashes on valid inputs
- [ ] Stage-forbidden concepts are not present in the codebase

### Documentation
- [ ] `docs/setup.md` works — someone else could run it
- [ ] `docs/run.md` covers all core flows
- [ ] `docs/decisions.md` has at least 3 documented decisions

### Reflection
- [ ] `docs/retrospective.md` is complete (see template)

---

## 10. Claude Roles in This Project

Claude participates in two distinct roles per stage. These should be invoked explicitly and separately.

### Role 1: Code Reviewer
- Reviews code for paradigm correctness (not just syntax)
- Flags violations of forbidden concepts
- Compares implementation against the spec
- Does NOT rewrite code — gives feedback only (unless asked)

### Role 2: Tester
- Generates test scenarios from `test_cases.md`
- Executes or simulates manual test flows
- Reports deviations from expected behavior
- Suggests missing edge cases

> When starting a Claude conversation in either role, reference:
> - The stage number and stack
> - The relevant spec section
> - The specific scope of the request

---

## 11. Learning Objectives (Explicit)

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

## 12. AI Usage Rules

### Required for every Claude Code session
- Provide stage number
- Provide relevant spec section
- Define clear scope of the request

### Allowed
- Generate specs (with review)
- Generate small, scoped modules
- Generate test cases and edge cases
- Review code against specs
- Explain concepts and trade-offs

### Forbidden
- Full system generation without spec
- Introducing future-stage concepts
- Changing architecture without spec update
- Generating code the developer hasn't understood

---

## 13. Retrospective

After completing each stage, a `docs/retrospective.md` is written.
See `/templates/retrospective-template.md` for structure.

---

## 14. Evolution Rule

When starting a new stage:

**You MUST:**
- Rewrite the PRD for the new stage
- Redefine the domain model (extend, don't copy)
- Re-evaluate what the constraint means in this context
- Update `decisions.md` from scratch
- Write a new `CLAUDE.md` from the template

**You MUST NOT:**
- Copy specs from the previous stage
- Assume the same architecture applies
- Introduce tooling or concepts not defined for this stage

---

*Last updated: project initialization*
*Next review: after Stage 1 completion*
