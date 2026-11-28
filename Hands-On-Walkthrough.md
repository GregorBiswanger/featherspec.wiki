# Hands-On Walkthrough

One complete SDD cycle on a toy project, in about 45 minutes. Works in Claude Code and in
GitHub Copilot — the commands are identical.

This is a workshop exercise: **work in pairs**. One person is the **Product Owner (PO)**, one is
the **Developer (Dev)**. You sit at the same machine and take turns deliberately. In PO phases
only the PO types; in Dev phases only the Dev types. That discipline *is* the lesson.

Doing it alone? Then switch hats consciously at each phase boundary and notice how different the
two roles feel.

## The demo app: Tip Splitter

A tiny HTTP service that splits a restaurant bill fairly across several people. Inputs: bill
amount, tip percentage, number of people. Outputs: the amount per person and the total tip. No
database, no frontend, no login — just enough for the whole SDD cycle to run through visibly once.

## Preparation · PO + Dev

Create an empty project from the template and open **that folder** in your tool — not a parent
folder, or the slash commands will not appear.

```bash
git clone https://github.com/GregorBiswanger/featherspec.git tip-splitter
cd tip-splitter
rm -rf .git
git init
```

(On Windows PowerShell: `Remove-Item -Recurse -Force .git`. With Node.js installed,
`npx degit GregorBiswanger/featherspec tip-splitter` replaces the clone and the two cleanup
lines.)

**Claude Code:** run `claude` in the folder. Type `/` and check that the `sdd-` commands appear.

**GitHub Copilot:** open the folder in VS Code, open Copilot Chat
(<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd> + <kbd>I</kbd>), switch to **Agent** mode, pick
the **SpecDrivenAgent** persona. Type `/` and check that `sdd-setup`, `sdd-specify`, `sdd-plan`,
`sdd-compile` and `sdd-lifecycle` appear. Missing? Restart VS Code completely — not just a
window reload.

**Optional, FeatherSpec Studio:** a visual view of your specs, plans and next steps — in VS Code
from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GregorBiswanger.featherspec-studio),
and in Rider, WebStorm and other JetBrains IDEs from the
[JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36558-featherspec-studio).

## Part 1 · Setup — PO + Dev

Once per project. Creates the Memory Bank, fills the architecture snapshot, and pins down the
working agreements.

```text
/sdd-setup
```

Answer the language question with whatever your team documents in — `English`, `Deutsch`, … —
and then the short wizard. Two of its steps are agreements, not data entry: the **quality gate**
(the wizard proposes exact lint / type-check / test commands from the detected stack, to run
after every implementation step until zero warnings and errors) and the **TDD working mode** (a
strict default is presented — test first, failing through a `Not implemented` stub, and a stop
after every new or changed test for your confirmation — you say whether it fits, no quiz). If
the repo has no commit yet, the wizard ends by proposing a baseline commit; later plan baselines
and safe file moves depend on it.

> Start the next command in a **new session** — in VS Code a new session, not a second chat
> inside the one that ran setup. A session keeps the `AGENTS.md` it started with, and that is
> the one from before setup: wrong language, no working agreements.

> **Learning point:** open `.memory-bank/`. That is the long-term memory. Everything decided
> here survives closing the tool, switching to the other assistant, and next Monday. That is what
> separates SDD from a throwaway chat.

## Part 2 · What and why — PO only

The PO writes the specification from the user's point of view. No tech stack. Not one word about
Node.js.

### 2.1 · Specify

```text
/sdd-specify I want a small service that splits a restaurant bill fairly across several
people. A user gives three things: the bill amount, a tip percentage and the number of
people. The service returns what each person pays in total (including tip) and how large
the total tip is.

Goal: a group at the table knows within seconds what everyone owes, without doing mental
arithmetic.

Success criteria:
- The per-person result is always rounded to two decimal places.
- The individual amounts add back up to the total (no cents lost to rounding).
- A response arrives in under a second.

Out of scope: no login, no persistence, no currency conversion, no splitting by what each
person ordered.
```

The assistant now runs its interview — one question per message — about users, roles, edge cases
and acceptance criteria. Answer as the PO. Short answers are fine.

> **Learning point:** pause and notice what is *not* in there. No "build a REST API", no "use
> Express", no endpoint paths. Only the problem and what success means. The *how* comes from the
> Dev in a minute.

### 2.2 · Sharpen the edge cases

As a follow-up message in the same chat:

```text
Add these rules to the spec:
- 0 or fewer people returns a clear error message, not a calculation.
- A negative tip percentage is not allowed and returns an error. 0 percent is allowed.
- A bill amount of 0 is allowed and yields 0 per person.
- Leftover rounding cents are added to the first person, so the sum comes out exactly.
```

> **Learning point:** the rounding-cents rule is a genuine **product decision**. The AI cannot
> guess it and the Dev is not allowed to invent it. That is exactly why the PO is in the room.

### 2.3 · Attack the spec before signing it

```text
/sdd-clarify
```

This reads the spec **as a stranger** — no memory of the conversation you just had — and comes
back with six short lists: contradictions, terms used in two senses, criteria nothing can
decide, implementation posing as intent, failure modes nobody named, and guesses dressed as
decisions. Below them it says how many findings there are, how many of them block planning,
and offers to go through them with you one at a time — as a pick list where your tool has one.

> **Learning point:** read the output together, then ask the room: *how many of these could we
> have caught ourselves?* Usually one or two. The rest were invisible from inside the
> conversation that produced them — which is the entire argument for a second pass. The context
> that created an ambiguity is structurally the worst placed to find it.

Say **yes** to the walkthrough. Each message is one finding with a few options; one of them is
marked *recommended* only where the spec itself supports it. The PO answers — a letter, their
own words, or *skip*. Skip at least one on purpose and stop before the end: afterwards open
the spec. The decisions you confirmed are in it, and everything you skipped or never reached
sits under *Open points* as an open question. Fix it now or accept the risk knowingly — both
are legitimate; silently ignoring it is not.

### 2.4 · Sign off

The PO reads the generated spec in `.specs/backlog/`, checks it, and says out loud:
**"Spec approved."** Then hand the keyboard to the Dev.

You should now have:

```text
.specs/backlog/0001-tip-splitter.md
```

with `**Status:** Draft` and a list of `AC-001`, `AC-002`, … criteria.

## Part 3 · The how — Dev only

Now only the Dev types. The PO watches and does not intervene.

### 3.1 · Plan

```text
/sdd-plan We build this as a minimal HTTP service with Node.js and the built-in http module,
without external frameworks. A single POST endpoint /split takes JSON with the fields amount,
tipPercent and people, and returns JSON with perPerson and totalTip. Input validation happens
in the service. The calculation lives in its own testable module. We write unit tests with
the built-in node:test runner. No database, no build step.
```

This writes `.specs/backlog/0001-tip-splitter.plan.md` next to the spec: numbered baby steps
(`T-001`, `T-002`, …), each with a `Verify:` line and an empty `Verified:` field, plus a research
section, a traceability table and a session-handoff block. Then it **stops** and hands the plan
back — planning does not touch code.

**Now actually read it. Both of you, out loud, for five minutes.** This is the exercise most
worth doing properly, and the one every team skips in real life.

You are not hunting for bugs. You are checking that you agree on the *why* and the *ordering* —
does step three really need step two first, is the risky part early enough, is anything missing.
A wrong step produces hundreds of wrong lines; a wrong line produces one. Two hundred lines of
plan versus two thousand lines of diff is not a close call.

Say which steps look wrong before a single line is written.

> **Learning point:** the Dev just made a dozen decisions the PO never saw — the `http` module
> instead of Express, a separate calculation module, `node:test`. The PO has no business in any
> of them. And conversely: the Dev should never have invented the rounding-cents rule.

### 3.2 · Move to active

Approving the plan is not the start of the work. Before implementation, the pair — spec and plan
together — moves from `.specs/backlog/` to `.specs/active/` and the spec status becomes
`In Progress`. Implementation happens in `active/`, not in `backlog/`.

You do not have to type `/sdd-lifecycle` for it: an explicit start signal like `Implement T-001.`
or `start T-001` covers the still-pending move — the assistant performs it per `/sdd-lifecycle`'s
procedure and says so.

### 3.3 · Implement

```text
Implement.
```

The assistant works the next step and stops with a short report and a commit proposal; say
`Implement.` again for the next one, or ask for the whole stage or the whole plan when it should
run through. With the default TDD agreement it first shows you the test it wrote, red, and
waits for your yes — that stop is never skipped or asked in advance. After every step it runs
the `Verify:` command and writes what came back into `Verified:` as it ticks the checkbox —
one edit, in the same change set as the code. The real file paths and the deciding test in the
traceability table, `Current step`, the session handoff and `activeContext.md` follow when the
stage ends, in one pass.

Open the plan file and look at a finished step. `Verified:` should read something like
`2026-08-03 · node --test · 7 passed`. If it is empty and the box is ticked anyway, you have
caught the failure mode this field exists for: an agent optimises for reporting completion, and
a checkbox costs nothing to tick.

Try this: close the session halfway through and start a new one with `/sdd-plan`. It reads the
plan, checks it against `git status`, and tells you in three lines what is done, what is next and
what blocks it.

### 3.4 · Verify

In the terminal:

```bash
node --test
```

```bash
node server.js
```

And in a second terminal:

```bash
curl -X POST http://localhost:3000/split -H "Content-Type: application/json" -d "{\"amount\": 100, \"tipPercent\": 10, \"people\": 3}"
```

Expect roughly `36.67 / 36.67 / 36.66` per person — the leftover cent goes to person one — and a
total tip of `10`.

### 3.5 · Secure the state

Open a new session for this one — the assistant never starts the check itself; after the last
step it only recommends it. Best is a strong model from another model family than the one that
implemented (Claude after GPT, or the other way round): a judge tends to pass what its own
family wrote.

```text
/sdd-compile
```

You get the readiness brief. It opens with a **verdict** — `READY`, `NOT READY`, or
`NOT READY — unverified` — then every acceptance criterion marked satisfied or pending *with
evidence*, open plan steps, docs-sync status, and the next three actions.

Look hard at the evidence column, because that word has a narrow definition here: a test name
and its output, or a command and its output. Not a step ID. Not a sentence explaining what the
code does — that is the code describing itself through the thing that wrote it. If a criterion
shows prose instead of an artifact, it should say `pending`, and if it says `satisfied` anyway,
you have found something worth discussing in the retro.

Green tests are not the end of the check either. Since 1.9.0 the brief reads the code against
each criterion's wording and runs the cases the spec itself states — the `10.10 @ 5 %` example
under the rounding rule, the "0 people" problem case, the boundaries the business rules name. A
stated case the code fails marks the criterion pending, whatever the test says. Want to see it
bite? Flip the rounding to round half *down*, make the test expect the new value, and run
`/sdd-compile` again: the suite is green and the verdict is `NOT READY`, with the spec's own
example as the counterexample. That is the difference between a test that proves the criterion
and a test that proves itself.

The Dev says out loud: **"Implementation done, tests green."** Keyboard back to the PO.

## Part 4 · Acceptance — PO only

The PO does not review the code. The PO checks **every acceptance criterion they wrote
themselves** — with exactly the edge cases from Part 2.

**Normal case:**

```bash
curl -X POST http://localhost:3000/split -H "Content-Type: application/json" -d "{\"amount\": 50, \"tipPercent\": 0, \"people\": 2}"
```

**Edge case "0 people" — must return an error, not a calculation:**

```bash
curl -X POST http://localhost:3000/split -H "Content-Type: application/json" -d "{\"amount\": 50, \"tipPercent\": 10, \"people\": 0}"
```

**Edge case "rounding adds up" — the three amounts must total exactly 100:**

```bash
curl -X POST http://localhost:3000/split -H "Content-Type: application/json" -d "{\"amount\": 100, \"tipPercent\": 0, \"people\": 3}"
```

> **The most important learning point of the day:** you check against **your own criteria from
> the spec**, not against a gut feeling. If "actually I'd also like X" occurs to you now — that
> is not the Dev's mistake. It was not in the spec. That is the next iteration, a new
> `/sdd-specify`.

### 4.2 · Close the lifecycle

```text
/sdd-lifecycle
```

Here spec and plan part ways. The spec moves to `.specs/done/` and its status becomes
`Implemented`. The plan is archived **frozen** into `.specs/plan-archive/` under a dated name —
the date is the completion day — with one closing edit (status `Done`, handoff closed, a
`**Spec:**` backlink) and is never edited or deleted after that. The spec keeps hold of it: a
`**Plan:**` line pointing into `plan-archive/`, plus a dated entry in `## Plan history` — one
line per iteration, append-only. `.memory-bank/activeContext.md` is reset to its skeleton with
`Current phase: idle`.

The hand-off ends with a warning — take it seriously in the workshop too: close any still-open
editor tabs or pending review buffers of the moved files **now**, because a later "save all"
resurrects them at the old path. Then run `/sdd-overview` once; its duplicate warning is the
re-check `/sdd-lifecycle` cannot perform after it ends.

You should end with exactly this:

```text
.specs/done/0001-tip-splitter.md                           ← Status: Implemented, links the plan
.specs/plan-archive/0001-tip-splitter.2026-08-03.plan.md   ← frozen, Status: Done
.specs/active/                                             ← empty again
.memory-bank/activeContext.md                              ← skeleton, Current phase: idle
```

The spec stays as a versioned living document — the basis for the next iteration.

## The whole flow at a glance

| Phase | Who | Command | What happens |
| --- | --- | --- | --- |
| Setup | PO + Dev | `/sdd-setup` | Memory Bank, architecture snapshot, working agreements |
| Specify | PO | `/sdd-specify …` | what and why, success criteria, scope |
| Sharpen | PO | follow-up message | edge cases and product rules |
| Clarify | PO + Dev | `/sdd-clarify` | a cold second pass finds what the conversation hid; the walkthrough settles it one question at a time |
| Sign off | PO | — | "Spec approved", swap seats |
| Plan | Dev | `/sdd-plan …` | tech stack, module structure, baby steps |
| **Read the plan** | **PO + Dev** | — | **the cheapest review in the cycle — do not skip it** |
| Start | Dev | `/sdd-lifecycle` | pair → `active/`, spec `In Progress` — the start signal covers it |
| Implement | Dev | `Implement.` | code step by step with a stop after each, `Verified:` filled per step, plan synced at each stage end |
| Verify | Dev | `node --test` | tests green, app runs |
| Compile | Dev | `/sdd-compile` | verdict + evidence + spec fidelity per criterion, swap seats |
| Accept | PO | `curl` against the criteria | check against your own acceptance criteria |
| Close | PO | `/sdd-lifecycle` | spec → `done/`, plan frozen into `plan-archive/`, iteration finished |

Two rows are not commands. That is deliberate: the two moments with the highest leverage in this
whole flow are a human reading something, not a tool producing something.

## If there is time: a second iteration

The PO now also wants each person's amount rounded **up to the next whole euro**.

Run `/sdd-specify` again against the existing spec, then `/sdd-plan`. Watch what happens in
Mode C: the spec moves back to `active/` — alone — and before writing anything, the archived
plan's traceability table is read **in reverse** to tell you which steps and which files that
one changed rule reaches. Then a **fresh** plan lands beside the spec; the archived one stays
frozen. One immutable plan per iteration, all of them listed in `## Plan history`.

The second lap is noticeably faster — the Memory Bank already knows the context, and the spec is
the starting point rather than a blank page. That is the payoff of writing it down.

One last note, not a step: when the persistent markdown grows noisy over many iterations,
`/sdd-clean` dedupes and compacts it safely and reports the tokens saved. A fresh workshop
project gives it nothing to do — it is a fallback tidy-up, not part of the cycle.

## Optional: two workers on one plan

Since 1.10.0. Ten minutes, Dev at the keyboard; works best right after the first cycle. Ask for
a change with two halves that do not touch each other:

```text
/sdd-specify Two additions. First: a function that formats a split result as plain text for a
chat message, one line per person. Second: a function that exports the same result as CSV with
a header row. Both are library functions with their own tests; the HTTP endpoint stays as it is.
```

Answer the interview briefly, then plan. `/sdd-plan` looks for independent steps in every
plan; the extra sentence asks it to shape the slices for that:

```text
/sdd-plan Cut it for parallel work.
```

Read the plan's `## Stages`: the two functions should sit on one line joined by `‖`, each
step with its own `Files:` line, and the list closes with `Parallel: stage …`. Then say
`Implement.` — the assistant asks once how to run the `‖` stage, says what each way changes
and recommends one. Answer **subagents** and watch `.memory-bank/`: two return notes
(`activeContext.0002-T-00x.md`) appear, the main session re-runs both checks, ticks both steps
and deletes the notes. Or answer **other agents**, paste the printed start line into a second
session — the other tool, if you have both — and tell the first one when it is back.

> **Learning point:** on a change this small the parallel run is not faster — each worker has
> to read itself in first. What you are looking at is the protocol: one writer for the plan,
> any number of hands for the code. It starts paying when the halves are whole modules.
> Everything else: [Parallel Work](Parallel-Work).

## Optional: link the spec to a ticket

Works the same with GitHub Issues or Jira. Set `IssueTracker:` in `AGENTS.md` to `github` or
`jira` (re-run `/sdd-setup`, or edit the line), then run `/sdd-specify` for one small feature and
answer **yes** to *Create a ticket for this spec?*. Move it with `/sdd-lifecycle <spec> active`,
answer **yes** once more — and look at the ticket in your tracker: created from the spec, now
*In Progress*. Connecting your tracker and everything else: [Issue Tracker Link](Issue-Tracker-Link).

## Optional: code first, spec second

Not every change arrives spec-first. Try the reverse direction on the app you just built —
Dev and PO together, ten minutes.

1. **Dev — build something without a spec.** Ask the assistant directly, no `/sdd-*` command:
   *"Add a `GET /health` endpoint that answers `{ "status": "ok" }` and refuses every other
   method — tests included."* Let it implement and run the quality gate.
2. **Dev — reconstruct it:** `/sdd-reverse-specify src/`. Confirm the short functional
   description, then look at the **capability map**: the health check should appear as its own
   capability in plain words, next to *Split a bill* — not as `server.js`. Answer which one to
   reconstruct (the health check) and let the scout read.
3. **PO — validate.** The candidate in `.sdd-reverse/candidates/` is *not* a spec yet: every
   rule is `[Inferred]` or `[Uncertain]`. Answer the questions — each states what the app does
   today and asks whether that is how you know it; doubts come first, the rest as one batched
   confirmation. Try each answer once: **correct**, **not correct** on one item (say what you
   believe happens instead), **don't know** on another. Then say the capability is
   sufficiently validated.
4. **Both — look at the result.** `.specs/done/NNNN-…md` is a normal spec with
   `**Status:** Baseline`, `**Origin:** Reverse — Brownfield`, your name under
   `**Validated by:**`, and a `## Technical Reference` of a few lines. No plan was invented,
   nothing landed in `backlog/`, and the candidate is gone. The item you did not know is
   still visible under *Open points* — and the one you called not correct is either fixed or
   kept there as a finding with both views, never as a rule the code does not have.

What to notice: you were only asked whether the tool understood what the app does today —
never what it should do. That question belongs to the next change, which starts like every
other: `/sdd-specify` against that Baseline, then `/sdd-plan`.

---

*Adapted from the Spec-Driven Development hands-on workshop for Product Owners by
[Gregor Biswanger](https://github.com/GregorBiswanger).*
