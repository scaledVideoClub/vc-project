# Test Cases — Stage [N]: [Stack Name]

> Manual test scenarios for early stages.
> Structured/automated tests for later stages (5+).
> Every case must map to a PRD flow or business rule.

---

## Format

Each test case follows this structure:

```
TC-[ID]: [Name]
Ref:     [PRD Flow / Business Rule / Invariant]
Setup:   [Initial state required]
Steps:   [What to do]
Expect:  [What should happen]
```

---

## 1. Valid Cases

*Normal usage — system should work.*

---

**TC-001: [Name]**
- Ref: Flow 1 / BR-01
- Setup: [Required state]
- Steps:
  1. [Step]
  2. [Step]
- Expect: [Expected outcome]

---

**TC-002: [Name]**
- Ref:
- Setup:
- Steps:
  1.
- Expect:

---

## 2. Invalid Cases

*Input or state errors — system should reject gracefully.*

---

**TC-010: [Name]**
- Ref: BR-[X] / EC-[Y]
- Setup:
- Steps:
  1.
- Expect: [Error message or rejection behavior]

---

## 3. Edge Cases

*Boundary conditions and unusual but valid scenarios.*

---

**TC-020: [Name]**
- Ref: EC-[X] / INV-[Y]
- Setup:
- Steps:
  1.
- Expect:

---

## 4. Constraint Cases

*Specifically testing the stage constraint (stock or capacity).*

---

**TC-030: [Name] — Constraint at limit**
- Ref: Constraint / INV-[X]
- Setup: [Stock at 1 / Sessions at max]
- Steps:
  1.
- Expect: [Enforcement behavior]

**TC-031: [Name] — Constraint exceeded**
- Ref:
- Setup:
- Steps:
  1.
- Expect: [Rejection]

---

*Stage: [N] — [Stack]*
*Version: 1.0*
