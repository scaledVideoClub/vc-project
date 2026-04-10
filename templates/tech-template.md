# Tech Spec — Stage [N]: [Stack Name]

> How the system is built. Implementation decisions live here, not in the PRD.

---

## 1. Architecture Style

*One paragraph describing the architectural approach for this stage.*

**Style:** [e.g., Procedural / Event-driven / Layered / MVC]

**Key constraint this architecture enforces:** [e.g., No shared mutable state / All UI in forms / Services don't call each other directly]

---

## 2. Data Storage

| Storage | Type | What it holds |
|---------|------|--------------|
| [e.g., DBF files] | [File / DB / Memory] | [Entities stored] |

**Schema / File structure:**

```
[Entity]: field1 (type), field2 (type), ...
```

---

## 3. Module / Component Structure

```
[Module or file name]   → [Responsibility]
[Module or file name]   → [Responsibility]
```

---

## 4. Key Flows (Step by Step)

*Translate each PRD flow into concrete implementation steps.*

### Flow 1: [Name]

1. [Implementation step]
2. [Implementation step]
3. [Implementation step — include data access, validation, state change]

### Flow 2: [Name]
...

---

## 5. Validation Rules

| Field / Rule | Condition | Error behavior |
|--------------|-----------|---------------|
| | | |

---

## 6. Error Handling

*How the system handles and communicates errors in this stage.*

| Error type | Detection | User feedback |
|------------|-----------|--------------|
| | | |

---

## 7. Forbidden Patterns

*Patterns that would be natural in other stages but must not appear here.*

- No [pattern] — belongs to Stage [N+X]
- No [pattern] — out of scope for this paradigm

---

*Stage: [N] — [Stack]*
*Version: 1.0*
