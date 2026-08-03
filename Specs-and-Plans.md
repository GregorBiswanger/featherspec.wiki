# Specs and Plans

A spec says **what and why**. A plan says **how**, in steps small enough to verify one at a
time. They are two files that live side by side, move together, and together carry the whole
state of a piece of work.

## The lifecycle folders

Specs live under `.specs/`, organised by stage:

| Folder | Meaning |
| --- | --- |
| `.specs/backlog/` | ideas and not-yet-started specs |
| `.specs/active/` | specs currently being implemented |
| `.specs/done/` | implemented specs with passing acceptance criteria |

A spec exists in **exactly one** folder at a time. Moving means writing to the destination *and
deleting the original* — `/sdd-lifecycle` does this, including the duplicate check across all
three folders.

Each spec declares its status near the top:

```markdown
**Status:** Draft | In Progress | Implemented | Deprecated
```

When a spec is implemented and its tests pass: set the status to `Implemented`, de-duplicate,
move it to `done/`, delete the original, and reflect any architectural or process change in the
Memory Bank.

## Naming

```text
.specs/backlog/0007-user-login.md          the spec
.specs/backlog/0007-user-login.plan.md     its plan
```

`NNNN` is zero-padded and continues the highest number found across **all three** folders.
`slug` is short ASCII kebab-case derived from the title (accented and non-Latin characters are
transliterated). The plan is named after its spec with a `.plan.md` suffix, sits in the same
lifecycle folder, and always moves with it.

## The spec document

`/sdd-specify` writes it. Sections are used only when the idea needs them, dropped when it does
not, and renumbered consecutively so there are no gaps. Headings are written in `DocLanguage`.

```markdown
# <Title>

**Status:** Draft

## 1. Summary
## 2. Goal and problem
## 3. Users and roles
## 4. Scope
### In scope
### Out of scope
## 5. Functional flow
## 6. Business rules
## 7. Functional requirements
## 8. Data requirements
## 9. UI/UX requirements
## 10. Interfaces and integrations
## 11. Security, permissions and privacy
## 12. Non-functional requirements
## 13. Error cases and edge cases
## 14. Acceptance criteria
## 15. Technical notes for developers or AI agents
## 16. Assumptions
## 17. Open points
## 18. Definition of Ready
## 19. Definition of Done
## 20. Recommended next steps
```

### Acceptance criteria

Stable IDs, testable shape:

```text
AC-001: Given <starting point>, when <action>, then <expected result>.
```

Every must-requirement traces to at least one criterion, and every criterion is checkable by a
person or a test. This is what makes `/sdd-compile` able to report *satisfied* or *pending* with
evidence instead of an opinion.

### Definition of Ready

The spec is ready when goal and problem are unambiguous · user role and business value are clear
· scope and out-of-scope are documented · business rules are testable · at least the happy path
is described · relevant edge cases are described or deliberately left out · acceptance criteria
are measurable · data, permissions and constraints are clarified or marked as assumptions ·
open questions are visible.

### Definition of Done

Implementation is done when all must-requirements are built · all acceptance criteria pass ·
tests were added and run green · no out-of-scope functionality was added · security and privacy
requirements are met · error handling and relevant logging exist · assumptions were verified or
documented · docs and the architecture snapshot were updated where needed.

## The plan document

`/sdd-plan` writes it. The plan is the **persisted state of the work** — not a design essay.

```markdown
# Plan — <spec title>

**Spec:** [0007-user-login.md](0007-user-login.md)
**Status:** Not started
**Last updated:** <date>
**Current step:** T-001

## Approach

Two or three sentences: the strategy, why the steps are ordered this way, and which
`.memory-bank/*` files the implementation will touch.

## Research

- [Title](https://example.org/doc) — what it settled, retrieved <date>

## Steps

### T-001 — <short imperative title>

- [ ] **Covers:** AC-001, AC-002
- **Do:** what changes, in which files or modules
- **Verify:** command to run / test to add / observable result
- **Notes:** _(filled while implementing: deviations, findings)_

## Traceability

| Acceptance criterion | Steps | Code / files | State |
| --- | --- | --- | --- |
| AC-001 | T-001, T-004 | _(filled when the step lands)_ | open |

## Session handoff

- **Done so far:** —
- **Next action:** T-001
- **Open decisions:** —
- **Environment:** build, run and test commands needed to continue
```

Plan status vocabulary: `Not started | In Progress | Blocked | Done`. It is **separate** from
the spec's vocabulary and one never overwrites the other.

### What makes a step a baby step

- **One concern** — a schema change, one endpoint, one component, one test suite.
- **Small enough** to finish in one sitting and read in one diff.
- **Verifiable** — every step carries a `Verify:` line: a command to run, a test to add, or an
  observable result. If you cannot state one, the step is too big or too vague. Split it.
- **Ordered so the repo keeps working** after every step; risky or blocking parts come first.
- **Tied to the spec** — each step names the acceptance criteria it serves, every criterion is
  covered by at least one step, and pure scaffolding steps say so explicitly.

### Two duties that are not optional

**Keep it current in the same change set as the code.** The moment a step's state changes: tick
the checkbox, fill `Notes`, move `Current step`, refresh `Last updated`, rewrite
`Session handoff`. A new session must be able to resume from the plan alone. A plan that quietly
drifts from the code is worse than no plan.

**Keep traceability honest.** Fill the table with **real paths** (`src/auth/login.ts`, or
`file:symbol`) as soon as a step lands — never a path that does not exist yet; that is what
`Do:` is for.

### Step IDs are references

They are cited from commits, reports and the traceability table. Append new IDs instead of
renumbering, and strike obsolete steps with a one-line reason rather than deleting them.

## Why the traceability table is the point

It is what makes change cheap. When a requirement moves, `/sdd-plan` (Mode C) reads the table
**in reverse**: for every touched acceptance criterion it lists the steps and the code paths
already built from it, and reports that impact *before* anything is edited.

```text
AC-004 changed
  → T-003 (src/split/round.ts), T-006 (test/round.test.ts)
  → T-005 becomes obsolete: the old remainder handling no longer applies
```

That is the chain spec → plan → code, and it is the reason both files are worth keeping current.

## Where the rules live

The lifecycle policy — folder meanings, status vocabularies, the move procedure — is defined in
`AGENTS.md`, which is loaded in every session. The craft rules for *writing* these files live in
`.claude/rules/specs.md` and `.claude/rules/plans.md`, which load when a matching file is read.
`.specs/README.md` is orientation and links, not a restatement.

See [Design Decisions](Design-Decisions#the-three-documented-exceptions) for why `/sdd-specify`,
`/sdd-plan` and `/sdd-lifecycle` each restate a small set of essentials inline.
