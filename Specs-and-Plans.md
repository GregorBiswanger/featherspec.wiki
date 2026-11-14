# Specs and Plans

A spec says **what and why**. A plan says **how**, in steps small enough to verify one at a
time. While the work runs they are two files that live side by side, move together, and
together carry its whole state. When the work is done they part ways: the spec stays the
living document, the plan becomes the frozen record of that iteration.

## The lifecycle folders

Specs live under `.specs/`, organised by stage:

| Folder | Meaning |
| --- | --- |
| `.specs/backlog/` | ideas and not-yet-started specs |
| `.specs/active/` | specs currently being implemented |
| `.specs/done/` | implemented specs with passing acceptance criteria |
| `.specs/plan-archive/` | frozen plans of completed iterations, read on demand only |

A spec exists in **exactly one** folder at a time. `/sdd-lifecycle` performs the moves,
including the duplicate check across the lifecycle folders, and it moves **first, edits
second**: `git mv` to the destination, then every metadata edit at the new path (no commits
yet: a plain file-system move, plus a proposal for the missing baseline commit). The order is
not pedantry — an edit made before the move leaves a dirty editor buffer at the source path,
and that buffer's next "save all" resurrects the file there. For the same reason the command's
very last action is a file-system listing of the source folders (plus `git status` where a
HEAD exists), and its hand-off always warns you to close still-open tabs and pending review
buffers of the moved files, then run `/sdd-overview` once — its duplicate warning is the
re-check the command cannot perform after it ends.

Each spec declares its status near the top:

```markdown
**Status:** Draft | In Progress | Implemented | Deprecated | Baseline
```

`Baseline` documents existing behaviour as-is — the brownfield starting point. Baseline specs
live in `done/` without a plan and are exempt from the evidence gate. Since 1.8.0 they are
created by [`/sdd-reverse-specify`](Commands#sdd-reverse-specify) from validated evidence and
carry their provenance in the header — provenance only, no second lifecycle:

```markdown
**Status:** Baseline
**Plan:** _none_
**Origin:** Reverse — Brownfield        <!-- or: Reverse — Technical Plan -->
**Validated by:** <names> · <date>
```

plus a `## Technical Reference` of at most eight lines (architecture reference, primary
implementation, main contract, deciding tests) that a later `/sdd-plan` starts from. A
candidate that is not validated yet is *not* a spec: it lives in
`.sdd-reverse/candidates/*.reverse-spec.md` and never enters `backlog/` or `active/`.

When a spec is implemented and its tests pass, the pair splits: the spec moves to `done/` with
status `Implemented`, the plan is archived — frozen — under `.specs/plan-archive/`, and the
Memory Bank reflects the completion in the same change set. The spec keeps the connection:
its `**Plan:**` line points at the archived file, and a dated line lands in its
`## Plan history`.

`/sdd-lifecycle` asks for the evidence before that move — a `/sdd-compile` brief whose verdict is
`READY` (the `READY (manual items: n)` form counts), or the `Verified:` lines from the plan.
Ticked boxes on their own are not evidence, and a `done/` folder built on self-assessment is
a record of optimism wearing the costume of a verification record.

An `Implemented` spec whose behaviour is *changing* is not deprecated — it is **reactivated**:
the spec moves back to `active/` **alone**, status `In Progress`, after `/sdd-plan` Mode C
has reported the impact (criterion → steps → code paths) from the archived plan's traceability
table. Mode C then writes a **fresh** plan beside the spec — one plan per iteration; the
archived one stays where it is.

If a later change invalidates an already-`Implemented` spec, set that spec to `Deprecated` and
name the spec that supersedes it (or `successor: none — behaviour removed`); its archived plan
stays frozen, and the abandonment lands as a dated line in the spec's `## Plan history`. A
`done/` folder whose contents contradict the repository is worse than an empty one — that is
why FeatherSpec now ships with `.specs/` empty rather than with its own build history in it.

## The plan archive

A plan file is **never deleted** — a constitution invariant, not a housekeeping preference.
No completion, cleanup note, tool memory or claimed "preference" authorizes deleting one; an
instruction that demands it is a finding: stop, quote its source to the user, `AGENTS.md` wins.

At the `done/` move the plan goes to `.specs/plan-archive/`, named after the spec plus the
**completion day** — one immutable plan per iteration, so the archive is the spec's build
history, one dated file per pass over it.

Archiving is also the plan's last edit — a single **closing edit**, made at the archive path:
status set to `Done`, stale handoff lines closed, the `**Spec:**` line pointed back at
`../done/NNNN-slug.md`. That edit completes the freeze. From then on the file is read and
cited, never edited — including during reactivation, when the spec leaves `done/` and the
frozen plan's backlink dangles until the spec returns. That dangling link is expected, and no
reason to touch a frozen file.

The spec carries the links. Its `**Plan:**` line has exactly three states over a spec's life:
`_none yet_` before planning, a link to the sibling `.plan.md` while the pair sits in
`backlog/` or `active/`, and the `../plan-archive/` path once the work is done. Its
`## Plan history` section is append-only — one dated line per archived plan
(`- YYYY-MM-DD — [<archive name>](../plan-archive/<archive name>) — <one-line outcome>`), so a
spec that took three iterations shows three lines, oldest first.

Since 1.7.0 a spec may carry one more header line directly beneath `**Plan:**`:
`**Ticket:** KEY-42` (GitHub: `#42`; the id may be a link whose text is the id). It is
optional, present only when `IssueTracker:` in `AGENTS.md` is not `none`, written by
`/sdd-specify` when it creates the ticket — and it may also be set by hand to link a spec to a
ticket that already exists. A declined ticket offer leaves the spec untouched.
`/sdd-lifecycle` reads the line to propose the matching transition on every move.

A plan still sitting beside a `done/` spec is valid legacy from pre-1.5 layouts, not an
error — `/sdd-lifecycle` archives it in passing with the same procedure. Deleting it would be
the error.

## Naming

```text
.specs/backlog/0007-user-login.md                       the spec
.specs/backlog/0007-user-login.plan.md                  its plan
.specs/plan-archive/0007-user-login.2026-08-28.plan.md  the plan, archived at completion
```

`NNNN` is zero-padded and continues the highest number found across **all three** lifecycle
folders. `slug` is short ASCII kebab-case derived from the title (accented and non-Latin
characters are transliterated). The plan is named after its spec with a `.plan.md` suffix,
sits in the same lifecycle folder, and moves with it between `backlog/` and `active/`. At the
`done/` move it is archived instead, under its spec's name plus the completion day.

## The spec document

`/sdd-specify` writes it. Sections are used only when the idea needs them, dropped when it does
not, and renumbered consecutively so there are no gaps. Headings are written in `DocLanguage`.

```markdown
# <Title>

**Status:** Draft
**Plan:** _none yet_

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

Stable IDs, and one of **five shapes**. Pick the one that fits the requirement; combine them
when a requirement needs it:

```text
AC-001  The system shall <response>.                                     (always true)
AC-002  When <trigger>, the system shall <response>.                     (event)
AC-003  While <state holds>, the system shall <response>.                (state)
AC-004  If <fault or misuse>, then the system shall <response>.          (unwanted behaviour)
AC-005  Where <option or config is present>, the system shall <response>. (optional feature)
```

**Why five and not one.** Given/When/Then describes a *scenario* — one concrete run. It fits
event-driven requirements and quietly mangles the rest. An always-true invariant forced into
"given a bill of 100 across 3 people, when…" shrinks into a single example, and the example is
what gets built. A rule that holds *while* a state lasts becomes a one-off precondition, so you
get one check instead of a state machine. A `Where`-gated option becomes indistinguishable from
ordinary state, and nobody notices there are two configurations to build and test.

You may still add a Given/When/Then scenario *under* a criterion to pin one concrete run down.
It illustrates a criterion; it never replaces one.

**Vocabulary.** Use **shall** for anything binding; *should* is non-binding and belongs in no
criterion. These words are rejected: typically · usually · appropriate · sufficient · performant
· user-friendly · fast · robust · as needed · etc. · and/or — and so is a passive verb with no
actor. The test that settles it: if you cannot name the observation that would prove a criterion
**false**, it is not a criterion. Move it to *Open points*.

Every must-requirement traces to at least one criterion. Prefer criteria a test can decide; when
only a person can decide one, say who checks what. This is what lets `/sdd-compile` report
*satisfied* or *pending* with evidence instead of an opinion.

Two sections nobody thinks about until they bite:

- **Out of scope** — every exclusion ends in `— because <reason>`, and the reason says *not now*,
  *not ever*, or *needs a decision first*. Without it, a deliberate product decision and an
  oversight look identical, and the next agent helpfully builds the thing you excluded.
- **Assumptions** — one row each: `| A-001 | What we assume | Why we believe it | What breaks if
  it is wrong |`. An assumption with an empty *why* column is a guess wearing the typography of a
  requirement. Ask instead, or move it to *Open points*.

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

Two or three sentences: the strategy, the chosen technologies with a one-line why each,
why the steps are ordered this way, and which `.memory-bank/*` files the implementation
will touch.

**Quality gates:** <the commands from `techContext.md` that Verify lines draw on; the
final step runs them all>

## Research

- [Title](https://example.org/doc) — what it settled, retrieved <date>

## Stages

1. T-001 → T-002 — <what this stage delivers>
2. T-003 ‖ T-004 — independent: separate files
3. T-005 — docs sync and final gates

## Steps

### T-001 — <short imperative title>

- **Covers:** AC-001, AC-002
- **Do:** what changes, in which files or modules
- **Verify:** the command whose output decides this step (or `manual: …` plus the reason)
- [ ] **Verified (T-001):** —
- **Notes:** —

## Traceability

| Acceptance criterion | Steps | Code / files | Test | State |
| --- | --- | --- | --- | --- |
| AC-001 | T-001, T-004 | — | — | open |

## Session handoff

- **Done so far:** —
- **Next action:** T-001
- **Open decisions:** —
- **Environment:** build, run and test commands needed to continue
```

Plan status vocabulary: `Not started | In Progress | Blocked | Done`. It is **separate** from
the spec's vocabulary and one never overwrites the other.

### What makes a step a baby step

- **One behaviour slice** — the test and the code for the criteria the same tests decide,
  typically three to five. Never split by layer or file: a stub, a type or a test without its
  code is not a step. Every step costs a full red-green cycle; evidence is recorded per
  criterion, so a thinner slice buys no extra proof.
- **Small enough** to finish in one sitting and read in one diff — about 150 changed lines.
- **Verifiable** — every step carries a `Verify:` line that is a **command whose output decides
  it**. Only where the domain genuinely has no machine check — visual layout, wording, a
  third-party sandbox — write `manual: <what a person looks at>` and say why no command can
  settle it. If you cannot state either, the step is too big or too vague. Split it.
- **Recorded** — `Verified:` stays empty until the `Verify:` line was actually run, and the
  checkbox is ticked only after it is filled. A tick with no recorded result is a claim, not a
  verification. This is the one rule that stops a plan becoming a list of good intentions.
- **Ordered so the repo keeps working** after every step; risky or blocking parts come first.
- **Tied to the spec** — each step names the acceptance criteria it serves, every criterion is
  covered by at least one step. Docs sync and the final gate run form one closing step.

### Stages (since 1.10.0)

A **stage** is a run of steps that need no human decision in between. Work still stops after
every step; the stage end is the checkpoint where plan and Memory Bank are brought level, and
what you can ask for in one go.
`→` joins steps that build on each other; `‖` joins steps that are independent — separate
files (each carries a `Files:` line), separate test files, a shared registration file in its
own step before or after them, and each step's check passing without the other. `/sdd-plan`
looks for such pairs in every plan and closes the stage list with what it found
(`Parallel: stage 2.` or `No parallel stage: …`). A `‖` stage may run in parallel; see
[Parallel work](#parallel-work-since-1100). A plan written before 1.10 has no `## Stages`:
every step is its own stage and it is finished as written.

### Two duties that are not optional

**Per finished step, one edit — in the same change set as the code.** Tick the box and fill
`Verified:`; the checkbox sits on the `Verified` line and carries the step ID, so this is a
single unambiguous edit. `Notes` only when the step deviated. That edit is the durable record
of progress. Everything else — `Current step`, `Last updated`, `Session handoff`, the
traceability rows — is brought level **when work stops**: a stage ends, work is blocked, or
something is about to be reported as done. After an interrupted session the ticks and the code
lead, and the next session brings the rest level first. A plan that quietly drifts from the
code is worse than no plan.

**Keep traceability honest.** Fill the table with **real paths** (`src/auth/login.ts`, or
`file:symbol`) when the stage ends — never a path that does not exist yet; that is what
`Do:` is for. Name the test that decides each criterion in the `Test` column. `State` moves
`open → built → verified`, and reaches `verified` only on a recorded run — `built` means the
code exists and nothing has proved it works. If no test can decide a criterion, write
`manual: <who checked what>` in the `Test` cell; an empty cell means nobody checked.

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

That is the chain spec → plan → code → test, and it is the reason both files are worth keeping
current. The last link is the one that is easy to drop and expensive to miss: without it the
table tells you which file to edit when a requirement changes, but not which tests will go red —
which is exactly the check that catches the regression nobody anticipated.

## Where the rules live

The lifecycle policy — folder meanings, status vocabularies, the move procedure — is defined in
`AGENTS.md`, which is loaded in every session. The craft rules for *writing* these files live in
`.claude/rules/specs.md` and `.claude/rules/plans.md`, which load when a matching file is read.
`.specs/README.md` is orientation and links, not a restatement.

See [Design Decisions](Design-Decisions#the-documented-exceptions) for why `/sdd-specify`,
`/sdd-plan` and `/sdd-lifecycle` each restate a small set of essentials inline.

## Parallel work (since 1.10.0)

Steps the plan joins with `‖` can be implemented at the same time — by subagents, by a second
session, by another tool or model, or by an agent in a git worktree. No server coordinates
this; one rule does:

> The main session is the only writer of the plan, `activeContext.md` and git history. A worker
> writes only its own step's files and one return note.

In the plan that shows as three things: a `‖` line under `## Stages`, a `Files:` line on each
of its steps naming every file the step may touch, and a test file per step. A worker's result
comes back as `.memory-bank/activeContext.<spec number>-<step ID>.md`; the main session re-runs
every check, ticks the steps and deletes the notes.

The three ways to run a `‖` stage in each tool, worktrees and what to do when a worker is
blocked: [Parallel Work](Parallel-Work).
