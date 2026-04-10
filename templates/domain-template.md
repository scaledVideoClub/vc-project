# Domain Model — Stage [N]: [Stack Name]

> Entities, relationships, and invariants for this stage only.
> Do NOT include concepts from future stages.
> Reference domain-evolution.md to verify what belongs here.

---

## 1. Entities

### [Entity Name]

| Attribute | Type | Notes |
|-----------|------|-------|
| | | |

### [Entity Name]

| Attribute | Type | Notes |
|-----------|------|-------|
| | | |

---

## 2. Relationships

*How entities relate to each other.*

- [Entity A] has one/many [Entity B]
- [Entity B] belongs to [Entity A]
- ...

---

## 3. State Transitions

*For entities with lifecycle states.*

### [Entity with states]

```
[State A] → (action) → [State B]
[State B] → (action) → [State C]
[State B] → (action) → [State A]
```

**Valid states:** [list]
**Terminal states:** [list]

---

## 4. Invariants

*Rules that must always be true. The system must never violate these.*

- INV-01: [Invariant]
- INV-02: [Invariant]
- ...

---

## 5. Out of Scope

*Concepts that could logically belong here but are explicitly excluded from this stage.*

- [Concept] → appears in Stage [N+X]
- [Concept] → appears in Stage [N+Y]

---

*Stage: [N] — [Stack]*
*Version: 1.0*
