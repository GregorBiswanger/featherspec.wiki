# Commands

Both tools expose the same thirteen `/sdd-*` commands, because both execute the same body file
under `.claude/commands/`. Claude Code runs those files directly; GitHub Copilot reaches them
through a one-line loader in `.github/prompts/`.

| Command | Purpose |
| --- | --- |
| [`/sdd-overview`](#sdd-overview) | Workflow overview, current spec status, command list |
| [`/sdd-setup`](#sdd-setup) | Onboarding wizard: `DocLanguage`, Memory Bank, architecture snapshot, working agreements (quality gate, TDD working mode), issue tracker |
| [`/sdd-specify`](#sdd-specify) | Adaptive product-owner interview → lean spec with testable acceptance criteria |
| [`/sdd-clarify`](#sdd-clarify) | Adversarial pass over a spec: contradictions, ambiguity, untestable criteria, implementation posing as intent, missing failure modes; then an optional guided walkthrough of the findings |
| [`/sdd-plan`](#sdd-plan) | Spec → persisted baby-step plan file (research, resume, impact analysis) |
| [`/sdd-compile`](#sdd-compile) | Readiness check: verdict, evidence and spec fidelity per acceptance criterion, tests, rule check, docs sync |
| [`/sdd-architecture-update`](#sdd-architecture-update) | Detect drift, update snapshot + Memory Bank (confirmation gate) |
| [`/sdd-architecture-scan`](#sdd-architecture-scan) | Deep, resumable analysis of an existing codebase → fingerprint and knowledge records (first run and refresh) |
| [`/sdd-reverse-specify`](#sdd-reverse-specify) | Existing code, tests or plan → evidence → human validation → `Baseline` spec (brownfield, code-first) |
| [`/sdd-lifecycle`](#sdd-lifecycle) | Spec status, moves between `backlog/`, `active/`, `done/`, plan archiving at completion, ticket sync if linked |
| [`/sdd-style-update`](#sdd-style-update) | Capture coding style preferences into `AGENTS.md` |
| [`/sdd-featherspec-update`](#sdd-featherspec-update) | Template version check + safe update from a newer release (customizations preserved) |
| [`/sdd-clean`](#sdd-clean) | Context cleanup: dedupe and compact the persistent markdown safely, with a token report |

**Recommended flow:** `/sdd-specify` → `/sdd-clarify` → `/sdd-plan` → **read the plan** →
`/sdd-lifecycle` (backlog → active) → implement → `/sdd-compile` → `/sdd-lifecycle`
(active → done). The backlog → active move also rides on an explicit start signal — see
[`/sdd-plan`](#sdd-plan). Run `/sdd-architecture-update` whenever the
structure changes. On a brownfield repository, run `/sdd-architecture-scan` before the first
spec, and `/sdd-reverse-specify` for behaviour that already exists — see
[Adopting an Existing Codebase](Adopting-an-Existing-Codebase).

Two things in that flow are not commands. `/sdd-clarify` is, but the **plan review** is yours —
and it is the highest-leverage minute in the cycle, because a wrong step produces hundreds of
wrong lines while a wrong line produces one.

And not every change deserves the flow at all. A typo, a rename, a config value, a one-line fix
with an obvious test: take the [fast path](#the-fast-path) from `AGENTS.md`, say that you took
it, and move on.

## The fast path

`AGENTS.md` says *work spec-first for anything that changes behaviour* — deliberately not
*always*. A change smaller than the spec that would describe it is made directly, with no spec
and no plan. The rule is only that the assistant **says** it is taking the fast path, and notes
anything with regression risk in `activeContext.md`.

This is part of the method, not a loophole in it. A workflow that demands three Markdown files
for a typo teaches people that the workflow is theatre, and then they stop using it for the
changes that actually needed it.

## Why the `sdd-` prefix

It keeps the commands from shadowing Claude Code's built-in commands and groups them into one
autocomplete namespace: type `/sdd` and you see the whole workflow set.

## Why they never trigger on their own

Every body carries `disable-model-invocation: true`. A Claude Code command is otherwise
model-invocable, and these are workflows with side effects — they create files, move files and
delete files — so they run only when *you* invoke them. Copilot prompt files are user-invoked by
design, so the loaders need no equivalent flag.

## Passing arguments

Both tools append whatever you typed after the command to the invocation, so this works
everywhere:

```text
/sdd-plan .specs/active/0007-user-login.md
```

The bodies deliberately do **not** use `$ARGUMENTS`, `$0`/`$1` or `` !`shell` `` injection —
Copilot supports none of them. Instead each body says something like *"the user may name a spec
path after the command; if none is given, list the candidates and ask."* See
[Design Decisions](Design-Decisions#deliberate-constraints-in-the-shared-bodies).

---

## `/sdd-overview`

**Argument hint:** *(none)*

Your "where am I" command. It greets you as the repository's SDD assistant and reports the
current state:

- the `DocLanguage` value from `AGENTS.md`
- which specs sit in `.specs/backlog/`, `.specs/active/` and `.specs/done/`
- return notes in `.memory-bank/` — [parallel work](Parallel-Work) that came back and is not
  integrated yet (since 1.10.0)
- whether the working tree is clean (`git status --short`)

Since 1.10.0 it also catches two silent failures. **A misspelled settings key:** a key in the
`AGENTS.md` settings block that FeatherSpec does not know — `IssueTrackr` instead of
`IssueTracker` — is named together with the key it resembles, because until it is fixed the
setting it was meant for quietly runs on its default. **Ticket drift:** when specs carry a
`**Ticket:**` line, the report ends with one offer — *Compare the N tickets with the tracker?
(read-only, network)* — and on a yes shows one line per ticket whose state differs from the
spec's (`spec: In Progress · tracker: Done`). Matching tickets get no line. It asks instead of
just reading, because a network command is Ask-first in the constitution. More:
[Issue Tracker Link](Issue-Tracker-Link#drift-the-board-moved-without-the-spec).

While listing the specs it **warns** about the debris a lifecycle move can leave behind: the
same filename in more than one lifecycle folder; a `.plan.md` in `backlog/` or `active/` with
no same-name spec beside it, or whose stem already has a dated twin in `.specs/plan-archive/`
— a moved file resurrected by a later editor save; and a non-`Baseline` `done/` spec whose
`**Plan:**` line names no plan. Detection only — the fix belongs to `/sdd-lifecycle`, and that
is exactly why the lifecycle hand-off tells you to run this command once after a move.

If `DocLanguage` is still the default and the Memory Bank looks unseeded, it suggests
`/sdd-setup`. It then prints the operating protocol and the command list.

Run it at the start of a session, or whenever you have lost the thread.

---

## `/sdd-setup`

**Argument hint:** `[docLanguage] [projectName] [stack]` — or just answer the wizard

One-time onboarding. It opens under a 🪶 **FeatherSpec** banner with at most two English
sentences, then asks the language question — nothing else comes first, because everything
after it should already be in your language.

**Step 0 is always the same question:** *"In which language should the project documentation
Markdown files be written?"* If you do not answer, it infers the language from the conversation.
The answer is written to `DocLanguage` in `AGENTS.md` — the only place it lives. Only **after**
the choice comes the orientation — what SDD is, the operating protocol, the command table —
entirely in `DocLanguage`, so nobody gets an English lecture in a German project. A re-run
confirms the stored language in one line instead of re-asking: a re-run tunes, it does not
re-onboard.

**Then it checks the settings block (since 1.10.0).** A key FeatherSpec does not know — a typo
like `IssueTrackr`, a leftover from a hand edit — is named before the wizard writes anything
else: *"`IssueTrackr` is not a FeatherSpec setting — did you mean `IssueTracker`?"* It proposes
rename, remove or keep, and fixes nothing unasked. Why it matters: a misspelled key is not an
error, it is a setting that silently runs on its default.

**Step 1 asks what kind of repository this is.** It counts the source files outside the
template's own folders, states its guess, then asks: *"Is this a new project, or existing
software we are adopting?"* New project → the wizard below runs unchanged. Existing software →
it collects only the answers a human must give (project name, users, TDD working mode, coding
preferences) and runs `/sdd-architecture-scan`, which answers the rest from the code — see
[Adopting an Existing Codebase](Adopting-an-Existing-Codebase). Since 1.8.0 that path ends with
one optional offer, as its own final question: reconstruct the existing functional capabilities
with [`/sdd-reverse-specify`](#sdd-reverse-specify), starting from three to five areas the
wizard recommends from the confirmed snapshot. *No* writes nothing and changes nothing.

**Then it reads your repository before asking anything else** — manifests and lock files for the
stack, the tree's top two levels for entrypoints and modules, CI config and test scripts for
quality gates. Three of the eight wizard steps are things a repository states about itself, so
it pre-fills them and presents them for correction in one turn rather than asking you to
hand-type what `package.json` already says. Whatever you misremember would otherwise become the
seeded `techContext.md` that every later command trusts.

**How it asks:** every pre-fill names its source — "from `package.json`", "template default in
`AGENTS.md`" — never a vague "from your notes"; everything derivable arrives bundled into one
correct-anything confirmation, and only the genuinely open steps are asked, one per message.
Questions use the environment's structured question UI where one exists, plain markdown
otherwise — never a code fence, which kills wrapping in chat clients.

The wizard, in order: project name and one-liner · primary users · tech stack *(pre-filled)* ·
architecture style · repo entrypoints *(pre-filled)* · quality gate · TDD working mode · coding
preferences · issue tracker *(last, default `none`)*.

The issue-tracker question is deliberately the last one and costs nothing to skip: `none` keeps
the template exactly as before. `github`, `jira` or any other tracker name switches on the
ticket link described under [`IssueTracker`](Configuration#issuetracker) — the wizard asks for
the project key where a tracker needs one, never for credentials, and verifies nothing live.

Architecture style is asked even when it has a guess — it is the one item that needs
interpretation rather than reading, so it says what it inferred and lets you correct it.

**The quality gate and the TDD working mode are working agreements, and neither is ever
answered by assumption** — skip them and each is asked again, individually, before anything is
written. The quality gate is explained in plain language first (to keep AI-implemented code
trustworthy, linter and unit tests run after every completed implementation step, and the code
is fixed until both come back with zero warnings and zero errors), then proposed as **exact
commands from the detected stack** — `npx eslint .` → `npx tsc --noEmit` → `npm test`, not
"run your linter". It binds implementation steps only, never spec, plan or doc-only work. TDD
arrives as a strict **default to accept or change, not a quiz**: for new behaviour the test
comes first and fails through a `Not implemented` stub, so it fails for the right reason;
after writing or changing a test the assistant stops and asks whether the expectations are
right before implementing; a test that is green immediately because existing code already
covers it is fine, with a cheap negative control where possible.

**What it writes:**

- `.memory-bank/projectbrief.md` — mission and success criteria
- `.memory-bank/techContext.md` — stack, build/run/test, plus a *Quality gates* section with
  the confirmed commands in order — `/sdd-plan` reads them from here
- `.memory-bank/activeContext.md` — the compact dashboard structure (see [Memory Bank](Memory-Bank))
- `.memory-bank/systemPatterns.md` — initial patterns and decisions
- the `architecture:` snapshot in `AGENTS.md`, inferred from the real folder layout
- *Style & Output Preferences* in `AGENTS.md`, from what you stated — plus two bullets from
  the wizard: the quality-gate loop and the confirmed TDD working mode

Anything it had to assume is written down and confirmed with you. And if the repository has no
commit yet, it proposes a **baseline commit** (behind the Ask-first gate): plan baselines,
scope checks and safe lifecycle moves all anchor to one, and without it every later safety net
runs blind.

---

## `/sdd-specify`

**Argument hint:** `[idea or title] [area/module]`

An **adaptive interview**, not a form. The assistant acts as product owner, requirements
engineer and architect, and asks only the questions your particular idea actually needs.

**The interview rules are non-negotiable:**

- exactly **one question per message** — never a batch, never a checklist
- always shows progress: `Question 3 of 9 — Data`
- questions are plain markdown blockquotes, **never a code fence** (fences kill wrapping in
  chat clients), and carry a sourced suggestion wherever the repo or Memory Bank offers one —
  *(Suggestion from `projectbrief.md`: order data from the POS system — say "yes" or correct
  me)* — so you can answer in one word
- it **stays in the interviewee's world**: a product owner runs this command, so it asks
  business questions only — never HTTP methods, status codes, payload shapes, field names or
  storage; those land in *Technical notes* as assumptions and are decided in `/sdd-plan`. Only
  when you speak technically yourself may the interview follow you there
- never asks what the conversation, `.specs/` or the Memory Bank already answers
- one short confirmation per answer, then the next question
- thin answers are accepted; gaps become assumptions or open points, never invented facts
- what you said is the scope — everything else goes to *Out of Scope*

**Before asking anything** it reads the ground it already stands on: existing spec filenames
(for the next number and to avoid duplicates), `.memory-bank/techContext.md`,
`systemPatterns.md`, `activeContext.md`, and the `architecture:` snapshot. Stack and boundaries
are known, so it does not ask for them.

**Documenting what already exists is not its job.** Ask it to write down behaviour that is
already implemented and it hands over to [`/sdd-reverse-specify`](#sdd-reverse-specify) — the
only place where reconstruction, validation and the `Baseline` promotion live (before 1.8.0
this was a short *Baseline mode* inside `/sdd-specify`).

**On brownfield it reads the code too — before the first question.** Those Markdown files
*describe* the system; they are not the system, and they drift. So it finds the modules,
functions and tests the change would reach and the contracts they already imply — validation,
ordering, error shape, persisted format — and brings back a digest of about fifteen lines, not
the files themselves. Then it interviews you about the **delta** against what is actually there,
and asks you only for intent and the tacit rules the code cannot state.

This ordering is the whole answer to the most common criticism of spec-driven development: that
it works on greenfield and falls apart in a large existing codebase, because the spec keeps
missing context the agent never looked at. Explore first, then specify.

**Question budget** scales with complexity:

| Complexity | Questions |
| --- | --- |
| Small change | 5–7 |
| Normal feature | 8–12 |
| Complex feature | 12–16 |
| Critical enterprise / compliance / AI feature | 14–20 |

Additional blocks are triggered by what is in the idea — screens and forms pull in UI/UX and
error states; login and personal data pull in security and privacy; payment, law or medicine
pull in compliance and auditability; LLMs and agents pull in guardrails and human-in-the-loop.

The budget also scales **down**, and that matters more than it sounds. If the interview reaches
the top of that table, the honest answer is usually that this is two or three specs — so it says
so and offers to split before writing anything. A spec that outruns your next feedback signal is
not a specification, it is a forecast.

**Output:** `.specs/backlog/NNNN-slug.md`, always in `backlog/`, with `**Status:** Draft` under
the H1 and acceptance criteria in one of five shapes — always-true, event, state, unwanted
behaviour, optional feature — with `shall` for anything binding and a rejection list for the
words that make a criterion impossible to fail. See
[Acceptance criteria](Specs-and-Plans#acceptance-criteria) for why one shape was not enough.

Say "done", "that's enough" or "write the spec" at any point and it stops asking and writes with
what it has. Full document structure: [Specs and Plans](Specs-and-Plans).

**With an issue tracker configured** (`IssueTracker:` in `AGENTS.md` not `none`) the hand-off
offers to create a ticket for the spec *before* proposing the commit, so the committed spec
already carries its `**Ticket:**` line. The offer is Ask-first and never blocks: a "no" changes
nothing, a failure lands as `Ticket: pending — <reason>` in *Open points*.

---

## `/sdd-clarify`

**Argument hint:** `[path to spec]`

The adversarial pass. It reads a finished spec **as a stranger would** — no conversation
history, no benefit of the doubt — and returns six lists, one or two lines per finding:

1. **Contradictions** — two statements that cannot both hold. It looks hardest between sections
   nobody reads together: a business rule against an acceptance criterion, an out-of-scope entry
   against a functional requirement.
2. **Terms with more than one meaning** — words used in two senses, or domain terms never
   defined. *User*, *order*, *active*, *valid* and *sync* are the usual offenders.
3. **Criteria nothing can decide** — for each `AC-`, the observation that would prove it false.
   If there isn't one, it says so.
4. **Implementation posing as intent** — a requirement that names a technology, storage or
   framework where behaviour was meant; anything that stops being true if the stack is swapped.
5. **Failure modes the spec never names** — missing, malformed or duplicated input; an
   unreachable dependency; two users at once; a half-succeeded operation.
6. **Guesses dressed as decisions** — assumptions with an empty or circular "why we believe
   it", assumptions that are really undecided requirements, out-of-scope entries missing their
   "— because" reason.

It **lists first and resolves only with you.** That is the entire design. A model asked to
resolve an ambiguity resolves it silently with whatever is statistically plausible — which is
the failure this command exists to catch, not to reproduce. So while it lists it proposes
nothing. Below the lists it gives the count — *"9 findings, 5 block planning"*; a finding
blocks when a plan written from the spec as it stands would have to guess — and says plainly
whether the spec is safe to plan from.

**The walkthrough (since 1.10.0).** With findings on the table it ends with one offer — a pick
list where your tool has one: go through them one at a time. Say yes and each message is one finding — `Question 2 of 9`, the
quote, what goes wrong if it stays open, and two to four options that lead to different
outcomes. One option is marked **recommended** only when the spec, `AGENTS.md`, the Memory Bank
or the code supports it, and the support is named; where nothing does, it says so instead of
recommending what merely sounds plausible. You pick a letter, answer in your own words (it
reads your answer back before it counts), skip the finding, or stop. Blocking findings come
first; once they are settled it asks once whether to go on with the rest or park them.

When you are through — or stop — the confirmed decisions are written into the spec in one
pass, by the conventions of `/sdd-specify`'s revise mode: same file, affected sections only,
`AC-` IDs stable. Each decision is written at the precision you confirmed it — a number or a
new criterion your chosen option did not state goes to *Open points*, not into the spec.
Everything skipped or not reached lands there too, as an open question. Nothing you did not
confirm enters the spec. No findings, no offer. And the two older ways out remain: ask
for the details of any finding, or have all findings appended to *Open points* as they are.

**Why a separate command and not a better interview.** The context that produced an ambiguity is
structurally the worst placed to find it. `/sdd-specify` checking its own output is a reviewer
grading its own homework; `/sdd-clarify` starts cold, and that is its only real advantage. It
does not read the plan either — a plan that already resolved an ambiguity would hide it.

Without your yes it never edits the spec. Unresolved items belong in *Open points*, and that
call is yours.

---

## `/sdd-plan`

**Argument hint:** `[path to spec or plan]`

Planning produces a **file**, not a chat answer. A plan that lives only in the chat is gone when
the session ends. The command puts the model in a **software-architect role**: it decides the
*how*, grounded in the repository as it is and in source-backed facts — the spec owns the *what*.

It picks one of three modes automatically:

| Situation | Mode |
| --- | --- |
| The spec has no plan file yet | **A — plan from scratch** |
| A plan exists and work is unfinished | **B — resume** |
| The spec changed after its plan — beside it, or archived | **C — re-plan the delta** |

**Mode A** reads the spec, `AGENTS.md` and the Memory Bank — including the **quality gates**
`techContext.md` records (test, build, lint commands), which the plan names in its Approach
block and whose full run is always the final step; surveys the code the spec actually
touches (entrypoints, modules, the existing test setup); researches anything it would otherwise
guess; decomposes the work into baby steps; writes the plan file and sets the spec's
`**Plan:**` line to link it — then **stops** and hands it to you. Planning does not change code.

**If the survey contradicts the spec, it stops rather than plans around it.** A criterion that
assumes behaviour the code does not have, or ignores a caller it would break, is a spec defect —
it gets reported as one and the command switches to Mode C. Hardening a refuted spec into
numbered steps is how a small misunderstanding becomes an expensive one.

**Research prefers the web over recall.** A model's names, versions, defaults and idioms drift
after training, so whenever a search or fetch tool exists, **using it is the preferred path**
for every fact that cannot be verified from the repo — a library, framework or API,
version-specific behaviour, a protocol or regulation, a pattern where its knowledge may be
stale. It never quietly downgrades such a fact to an assumption just to skip the lookup.
Lookups are network access, so the Ask-first gate applies: the lookups are named and one yes
covers the whole research batch. Every source is recorded under `## Research` with a link and
a retrieval date — no link, no claim. Where the tool supports subagents, each lookup is
delegated to an isolated agent so only the distilled, source-backed finding enters the
planning context. Only when no web tool exists at all — or you decline the batch — does it
mark the affected steps as assumptions, and it hands you ready-made search queries so the
knowledge can still be pulled in.

**Baby steps** have a fixed shape: one behaviour slice each — the test and the code for the
criteria the same tests decide, typically three to five — small enough to read in one diff, ordered
so the repo keeps working after every step, tied to the acceptance criteria they serve — and
every one carries a `Verify:` line that is a **command whose output decides it**. Where no
machine check exists, it reads `manual: <what a person looks at>` plus the reason. If a step has
no verifiable outcome at all, it is too big and gets split. Rule of thumb for size: a step
covering one or two acceptance criteria with a few lines of code is a merge candidate, one
covering more than six a split candidate. Steps are grouped into **stages** — a few steps that
need no human decision in between; independent steps are joined with `‖` — the planner looks
for them in every plan and says under `## Stages` which stages may run in parallel, or why none.

**Then you read it.** The command names the plan, its step count and its riskiest step, and asks
which steps look wrong before anything is implemented. This is not politeness: under the leverage
ordering that governs agent work, bad research produces thousands of bad lines, a bad plan
hundreds, and a bad line one. Two hundred lines of plan is the cheapest review you will do all
cycle — and it is the one everybody skips. You are not hunting defects; you are agreeing on the
*why* and the *ordering*.

**Approving the plan approves the document, never the start of work.** Implementation begins
only on your explicit start signal — *"implement"*, *"start T-001"* — and *"the plan looks
good"* is not that signal. The start signal also covers a still-pending backlog → active move:
the assistant performs it as part of starting, following `/sdd-lifecycle`'s procedure, and
says so.

**Mode B** reads the plan first, checks `Current step` and `Session handoff` against
`git status --short` and the real code, and reports in three lines: what is done, what is next,
what blocks it. It then works **one step** and stops with a short report and a commit proposal;
ask for the whole stage or the whole plan when it should run through. After each finished step
it makes one edit, in the same change set as the code: tick the box and fill `Verified:` with
the command it ran and what came back. No recorded run, no tick. Real paths and the deciding
test in the traceability table, `Current step`, the handoff and `activeContext.md` follow when
the stage ends (the plan groups its steps under `## Stages`), when work is blocked, and before
anything is reported as done. A stop a working agreement asks for — the test review — is never
skipped or collected in advance: the assistant shows the tests it wrote and waits for your yes. A
stage whose steps are joined by `‖` may run in parallel: the assistant asks once per plan how,
says what each way changes and recommends one — see
[Specs & Plans](Specs-and-Plans#parallel-work-since-1100).

**Mode C** is the impact analysis. It reads the traceability table **in reverse**: for every
changed acceptance criterion it lists the steps and the code paths already built from it, and
reports that *before* editing anything. Only a still-active plan is extended in place — steps
appended, existing IDs never renumbered (they are references), obsolete steps struck with a
one-line reason rather than deleted. When the spec already sits in `done/` — its plan archived
under `.specs/plan-archive/`, or still beside it from a pre-1.5 layout — the impact report
comes first and the command then proposes the **reactivation move** via `/sdd-lifecycle`: the
spec alone returns to `active/` as `In Progress`, and Mode C writes a **fresh** plan beside
it, linking the archived predecessor from its Research section. The archived plan stays frozen
— read, never extended. A new slice of work gets a successor spec instead.

---

## `/sdd-compile`

**Argument hint:** `[path-to-spec.md] [runTests:true|false]`

The readiness brief. You start it — the assistant never runs it on its own after the last
step, it recommends it. It is strongest in a new session with a strong model from another
model family than the one that implemented. It gathers `git status --short` and
`git log --oneline -10`, reads the
spec, its plan — the `.plan.md` sibling, or for a completed iteration the archive entry the
spec's `**Plan:**` line names — `AGENTS.md` and `activeContext.md`, then reports:

- **Verdict** — `READY` · `READY (manual items: n)` · `NOT READY` · `NOT READY — unverified`,
  followed by the blockers. The manual-items form counts as `READY` for the lifecycle gate.
- **Current goal** — from the spec
- **Constraints** — from `AGENTS.md` and the spec
- **Architecture snapshot highlights** — the relevant parts
- **Acceptance criteria** — each one marked satisfied or pending, **with evidence** — and,
  since 1.9.0, read against the criterion's own wording (see below)
- **Plan state** — open vs. finished steps, whether the traceability table names real code paths
  and a test per criterion, any criterion no step covers, any finished step whose `Verified:`
  field is empty
- **Scope check** — every new or changed test mapped to a criterion or marked `scaffolding`, and
  since 1.9.0 any behaviour in the diff that no criterion and no plan step ordered
- **Rule check** *(since 1.9.0)* — the diff against the Non-negotiables and your *Style & Output
  Preferences* bullets, each breach quoting the rule; findings, never verdict, and "none" is a
  real answer
- **Do / Don't** — including your *Style & Output Preferences*
- **Docs sync** — `activeContext.md`'s `Last updated` line against your newest commit; do spec
  and plan statuses match what it just read; and are there stray copies in `.specs/` — a spec
  in two lifecycle folders, a plan whose stem already has a dated twin in `plan-archive/` —
  which are findings for `/sdd-lifecycle`, not verdict material
- **Next 3 steps** — concrete and actionable

**It certifies the state before the `done/` move.** The expected state is the spec
`In Progress` in `active/` with its plan `Done` beside it — that is correct, never a finding,
and the move *follows* a `READY` verdict rather than preceding it (`/sdd-lifecycle` demands
this brief first). A spec already in `done/` makes the run a post-hoc audit, and the brief
says so.

**Blockers are exactly four classes:** a criterion without evidence · a failing or unrun gate ·
a hole in the plan or its traceability · a working document that contradicts the code or a
constitution invariant — a non-`Baseline` `done/` spec without a plan link, a line announcing
a plan deletion. Nothing else blocks. Historical process deviations, wording drift in Memory
Bank prose and pending user acceptance are findings listed after the verdict, never verdict
material — acceptance is what `READY` *enables*, not its precondition. And a re-run on an
unchanged repository returns the same verdict with the same blockers; new nitpicks on
unchanged state are drift, not diligence.

**Evidence has a definition, and it is narrow.** A test name plus its pass/fail output, or a
command plus its output; a `file:line` is supporting context only — existing code proves
nothing about behaviour. A step ID is not evidence. A sentence describing the implementation
is not evidence — it is a restatement of the code by the thing that wrote the code. A
criterion with no machine artifact behind it is `pending`, with one exception: a check the
plan itself declared as `manual:` counts once recorded as `manual: <who> checked <what>,
<date>` — that is what fills the `(manual items: n)` verdict form. An undeclared hand-check
stays `pending`.

**A green test is not the last word (since 1.9.0).** A passing test proves that the code does
what the *test* says — not what the *spec* says, and an agent that wrote code and test together
made the test agree with the code. So the brief also reads the code each traceability row names
against the criterion's wording and runs the cases the spec itself states: its Given/When/Then
examples, the edge and problem cases of its catalogue, the boundaries its business rules name. A
stated case the code fails, shown as a command plus its output, makes that criterion `pending` —
its test proved the test, not the criterion. The source of a counterexample is bounded on
purpose: anything the spec does not state — exploratory inputs, magnitudes, encodings — is a
finding, never verdict material, so the verdict stays a function of the spec's text and the code
and a re-run on unchanged code returns it unchanged. In the release QA this is what separated
1.8.0 from 1.9.0: a half-down rounding defect whose tests had been bent to match was certified
`READY` by 1.8.0 and returns `NOT READY` on 1.9.0, with the spec's own `10.10 @ 5 %` example as
the counterexample.

**The suite runs unless you decline**, and the verdict is `NOT READY — unverified` whenever it
did not, however good the criteria look. It also **re-derives from the repository** rather than
summarising the plan: it reads the code and the tests before the plan's claims about them, and
treats a ticked box as a claim to check. If the same session implemented the work, it says so in
one line at the top — the context that produced a gap is the worst placed to find it, and the
least it can do is admit the conflict of interest.

---

## `/sdd-architecture-update`

**Argument hint:** `[focus: module|folder|area]` *(optional)*

Reconciles the `architecture:` snapshot in `AGENTS.md` with the repository as it actually is.

It inspects the real directory tree (top two levels), compares it with the snapshot, and
identifies what matters architecturally: new, moved or removed top-level folders; new
entrypoints, apps, services, packages or modules; changed boundaries or shared components.

Then it presents a **delta report** — what changed, why it matters, what it proposes to update.

**There is a confirmation gate.** Before writing anything it asks *"Is this the change you
expected?"* and *"Anything else I should include?"*. Only after you confirm does it update the
snapshot, `.memory-bank/systemPatterns.md` and `.memory-bank/activeContext.md`.

The constitution's drift rule spots drift during normal work and **proposes** the update; this
command is where the write happens. There is exactly one gate for that write, and it lives here.
An earlier version let "obvious" drift be written immediately while this command asked first —
which meant the same change resolved differently depending on which file happened to be in
context. One action, one autonomy level.

**Paired with `/sdd-architecture-scan`.** When reconciliation is not enough — several
structures the snapshot cannot place, snapshot paths that no longer exist, a focus area
sitting under `unmapped:` — the delta report recommends the deep scan instead of guessing. In
the other direction the scan never writes the snapshot itself: it ends by running this
workflow with its distilled findings as the observed state, so this confirmation gate stays
the snapshot's only write gate. A confirmed scan merge also sets `last deep scan` in the
snapshot comment, and when `.architecture/` maps exist, the affected ones are updated in the
same change set.

The drift rule is also scoped to **source** modules, entrypoints and top-level folders. Writing
a spec, a plan or a Memory Bank file does not trigger it — otherwise every `/sdd-specify` run
would start a drift check over a Markdown file in `backlog/`.

---

## `/sdd-architecture-scan`

**Argument hint:** `[focus path]` *(optional)*

The brownfield entry: a deep, resumable analysis of an existing codebase that ends in the
`architecture:` fingerprint. `/sdd-setup` runs it for you when you answer **existing
software**; type it yourself for the first scan of an adopted repository, or to refresh a
stale fingerprint — with a focus path, only that subtree is re-analyzed and merged. It is
token-intensive and says so up front — value, a planning figure and the cost levers —
before the first phase runs; numbers in
[Adopting an Existing Codebase](Adopting-an-Existing-Codebase#what-does-a-scan-cost).

**The files decide where it resumes, not the conversation.** No `.sdd-scan/_worklist.md` →
inventory runs. Worklist with pending units → scouts run. Everything done, or you say
*"distill what we have"* → synthesis runs. Close a session mid-scan and the next invocation
continues from the worklist with no repeated work.

**Inventory is git-only**, so it works wherever the repository does: `git ls-files` for tree
shape and manifests, `git rev-list --count` per folder for change frequency as a priority
signal. Facts go to `.sdd-scan/_inventory.md`, proposed analysis units to
`.sdd-scan/_worklist.md` — and then it stops at the **worklist gate**: unit boundaries need
human interpretation, so it says what it guessed and asks what to merge, split or defer. It
never proceeds on an unconfirmed worklist. That is the only gate this command adds.

**Scouts** — one isolated `sdd-scout` agent per pending unit, at most three in parallel —
each analyze exactly one unit reading file heads by default (full files only on budgeted
triggers, audited in the report header), write one report under `.sdd-scan/reports/` in
`DocLanguage`, and return at most five summary lines. A unit too large for one honest report is split into
child units on the worklist instead (depth capped at 3). Environments that cannot delegate
fall back to one unit per turn, worklist updated each time.

**Synthesis** merges reports bottom-up under strict curation — nothing an agent can infer
from the code in seconds, path patterns over path lists, documented commands executed once
(network-reaching ones ask first), the facts into `techContext.md`. If the snapshot cap would
evict navigation facts, per-module detail cascades into `.architecture/<unit>.md` maps.

**It separates what it saw from why it was meant that way** (since 1.6.0). Each
decision-relevant pattern becomes a *knowledge record* in `systemPatterns.md`: an observation
with at least one evidence path, plus a rationale that is either `decided` — naming the ADR,
the requirement document or the human confirmation it came from — or `unknown`. A reason found
in a code comment or a README is kept as a `candidate` with its source, never as an
established one; a reason nothing states is not written down at all. Two trusted documents
that disagree are both recorded under `conflict` and neither is chosen. Details:
[Memory Bank](Memory-Bank#systempatternsmd--knowledge-records).

**One bundled question, at the very end.** If unknowns remain that touch security, compliance
or data integrity — or a change someone is plausibly about to make — the hand-off asks once,
naming the subjects and their ids: clarify now, or later when a change touches them? "Later"
writes a dated deferral marker and asks nothing further. There is no second question, and no
"why does X exist?" quiz.

**It grades itself before handing over:** ten navigation questions, answered blind from the
distilled result, then verified against the repository — the score goes into the delta
report. The snapshot itself is written only by `/sdd-architecture-update`, which the scan
runs at the end exactly as if you had typed it. After a confirmed merge it asks once whether
to delete the raw `.sdd-scan/` analysis.

Full walkthrough with a transcript: [Adopting an Existing Codebase](Adopting-an-Existing-Codebase).

---

## `/sdd-reverse-specify`

**Argument hint:** `[target: path | folder | symbol | plan file]` *(optional)* · since 1.8.0

The reverse counterpart of `/sdd-specify`. `/sdd-specify` asks *what should the system do?*;
this command asks *what does the system do today — and did we understand it right?* Use it
for a brownfield application, for a feature that was built straight from a technical plan,
or for code that simply came first. Three rules govern it: code shows what the system does,
never what was meant; nothing reconstructed becomes a spec without a human's yes; and nobody
is asked what the system should do — that stays the question of `/sdd-specify`.

**The target is an analysis boundary, never a spec boundary.** Point it at
`src/orders/ApprovalService.cs`, `src/billing`, a symbol or a `*.plan.md` — one class may
carry several capabilities, one capability may span several classes. Without a target it
asks once: the whole application (navigated through the `architecture:` fingerprint — it
never rescans the repository blindly) or a specific area. It reuses what `projectbrief.md`,
existing specs and the conversation already say about the product and asks only what is
missing, at most four questions. That description is a hypothesis: description and code are
two sources of evidence that may disagree.

**The files decide where it resumes.** Everything lives in `.sdd-reverse/`: `_context.md`
(mode, target, the functional description with its sources), `_worklist.md` (the capability
map with a status per row: `pending | analyzed | validating | promoted | deferred |
rejected`), `candidates/` and `reports/`. Close the session anywhere; the next invocation
continues — and the validation can be done days later, by someone else.

**First gate — the capability map.** From the fingerprint and the *heads* of the entry
points only, it proposes what the software lets people do: verb + object in the actor's
words ("Approve an order"), never `OrderController`. You rename, merge, split, defer or
reject; each accepted row is one analysis round, and deferring costs nothing. In focused mode
the map is small and the question is which of the capabilities found in the target to
reconstruct.

**Evidence comes from isolated scouts.** For one capability at a time, `sdd-reverse-scout`
agents read the code through three lenses — entry and flow, rules and states, tests and
contracts — so their reports triangulate; a small capability gets one scout carrying all
three. A scout states what the code does, each statement with its `path:line`: never why,
never "intended", and never a value it did not read ("what such systems usually do" is not
evidence). Unreachable code is listed as unreferenced, not as behaviour. Environments that
cannot delegate work one lens per turn.

**Before you see it, the candidate is attacked once.** A `check` scout gets the finished
candidate and tries to prove every rule, criterion and finding false in the code — a missing
condition, a wrong order, a trigger not covered, a consequence that goes too far — and checks
that every evidence pointer resolves. Synthesis also walks the scout reports once more, so no
limit, rounding direction, ordering or unchecked bound stays behind. That round costs about a
third more per capability and is the reason the questions you get are worth answering.

**The candidate is a temporary, self-describing file** —
`.sdd-reverse/candidates/<slug>.reverse-spec.md`, headed by a banner, `**Status:** Reverse
candidate`, `**Origin:**` and `**Analyzed at:** <commit> · <date>`. Its body has the
structure of a `/sdd-specify` spec, so promotion is a move, not a rewrite. Every rule and
criterion carries exactly one marker:

| Marker | Meaning | Who writes it |
| --- | --- | --- |
| `[Inferred]` | read in a reachable code body, unambiguous, no source disagrees | synthesis |
| `[Uncertain]` | the code alone does not settle what an actor experiences: sources disagree, it depends on something outside the repository, or only names hint at it | synthesis |
| `[Confirmed]` | a human validated it | only the validation |

There are no percentages and no scores. Technology stays out of rules and criteria — class
names, endpoints and status codes live in the `## Evidence` table as pointers. Sources that
cannot both be true land in `## Conflicts` and are never resolved silently. Behaviour that
could harm or mislead a person — someone gets what is not theirs, loses input, waits without
an answer — and checks the code does not make become **findings**: stated as their
consequence for a person, kept under *Open points*, never a rule. Unreferenced code becomes a
check for a developer, never a rule.

**Second gate — validation: it checks its understanding, never your intent.** Every question
states what the system does today and asks whether that is how you know it — *"Today, a
member with a loan 21 days overdue cannot borrow another book. Is that how you know it?"*
Conflicts and `[Uncertain]` items come one per message, `[Inferred]` items in rounds of five
to seven as one confirmation, and the findings at the end in one message, for information —
there is nothing to decide about them. You answer *correct*, *not correct*, *don't know* or
*pause*, in your documentation language. Nobody is asked for a limit, a message, a time span
or a decision the system does not already have: that is the question of `/sdd-specify`, once
someone decides to change the behaviour. After *not correct* the command asks once what the
system does instead, as you know it, and looks for that in the code — if it misread, it fixes
the statement; if the code says otherwise, the statement leaves the spec and becomes a
finding that records both views. A belief never becomes a rule the code does not have, and a
wish you volunteer is kept verbatim as a wish for later. Anyone who knows the behaviour may
answer — a user, a product owner, a developer for technical-domain rules — and the
validator's name is recorded. Questions are about what an actor sees, does or decides, never
about where state is stored or which timer fires; a doubt only running the code can settle
becomes a check for a developer. Text people see — a message, a button — is quoted character
for character as the code has it, so a later test can assert it; a removed item's ID is never
reused, and *Open points* names it. This command never changes code.

**Promotion ends the special case.** Once you call a capability sufficiently validated, it
becomes `.specs/done/NNNN-<slug>.md` with `**Status:** Baseline`, `**Plan:** _none_`,
`**Origin:** Reverse — Brownfield` (or `Reverse — Technical Plan`) and `**Validated by:**`.
Markers disappear; reviewed but unresolved uncertainty, findings and wishes stay visible
under *Open points*.
Evidence and conflicts shrink to a `## Technical Reference` of at most eight lines — paths
and symbols that let a later `/sdd-plan` start without searching. No retrospective plan is
ever written, candidates never enter `backlog/` or `active/`, and from here on it is a
normal spec: a later change runs `/sdd-plan` and the usual lifecycle. The hand-off recommends
`/sdd-clarify` in a fresh context.

**What it deliberately does not do:** document the whole repository in one go, generate
architecture or API documentation, invent reasons, or load candidates into every session —
nothing in `AGENTS.md` ever points into `.sdd-reverse/`. Reconstruct what is about to change
or must be protected; the rest waits on the worklist. Background, costs and the honest
limits: [Adopting an Existing Codebase](Adopting-an-Existing-Codebase#reverse-specification).

---

## `/sdd-lifecycle`

**Argument hint:** `[spec path] [newStatus — vocabulary in AGENTS.md]`

Moves specs between `backlog/`, `active/` and `done/`, archives plans at completion, and keeps
statuses honest. A spec carrying a `**Ticket:**` line gets its tracker transition named inside
the same move proposal — into `active/` means "In Progress", into `done/` "Done" plus a one-line
completion comment, reactivation back to "In Progress", `Deprecated` closes with a comment naming
the successor. On GitHub, which has no status field, that is a comment on the active move, close
on done and reopen on reactivation — never invented labels. One yes covers move and transition;
the network write stays behind the Ask-first gate; a failing tracker is recorded in *Open points*
and never blocks the move.

**Drift check (since 1.10.0).** Right after your yes and before anything moves, it reads the
ticket's current state — the proposal says so, and your yes covers this read — and compares
it with the transition it is about to make. The ticket is already in the target state: it
says so and skips the redundant write and its comment. The ticket is *ahead* of the spec — "Done" on the board while the
spec is still `In Progress` or `Draft`: it names that and asks again before going on. The
board is a hint, never evidence; a move into `done/` stays gated on `/sdd-compile`. The ticket
was reopened: the normal transition runs and the reactivation proposal is offered. The tracker
cannot be read: drift is unknown and the move proceeds as before. A divergence is named, never
silently overwritten. More: [Issue Tracker Link](Issue-Tracker-Link#drift-the-board-moved-without-the-spec).

**The safety rules it enforces:**

- **No duplicates.** A spec exists in exactly one lifecycle folder. Moving means writing to the
  destination *and deleting the original*.
- **Duplicate check first.** Before moving, all three folders are scanned for the same
  filename. The copy holding the current working state stays — normally the one being moved —
  and the rest go; if it is unclear which is current, it asks. For a duplicated plan this is
  the one sanctioned removal: the never-deleted rule protects the plan's content, not stray
  redundant copies of it.
- **Plans travel with their spec** between `backlog/` and `active/`. At the `done/` move the
  spec moves alone and the plan is **archived**: frozen under
  `.specs/plan-archive/NNNN-slug.YYYY-MM-DD.plan.md` (dated with the completion day), linked
  from the spec's `**Plan:**` line, and appended as one dated line to the spec's append-only
  `## Plan history`. One immutable plan per iteration: reactivating a `done/` spec moves the
  spec alone back to `active/`, and `/sdd-plan` Mode C writes a fresh plan beside it. A plan
  still sitting beside a `done/` spec is valid pre-1.5 legacy — archived in passing, never
  deleted.
- **A plan file is never deleted.** A constitution invariant, restated in the body because this
  command holds the delete authority for moves. No handoff line, Memory Bank note, tool memory
  or claimed "preference" authorizes it — meeting such a demand is a finding: stop, quote the
  source, `AGENTS.md` wins. Archived plans are read, never edited; the single closing edit made
  while archiving — `**Status:** Done`, stale handoff lines closed, `**Spec:**` pointed back at
  `../done/` — completes the freeze.
- **Separate status vocabularies.** A spec uses
  `Draft | In Progress | Implemented | Deprecated | Baseline`;
  a plan uses `Not started | In Progress | Blocked | Done`. One never overwrites the other.
- **Before `done/`:** the plan is checked too — every step ticked **and its `Verified:` field
  filled**, the traceability table filled with real code paths and a test per criterion, and no
  [return note](Parallel-Work) left unintegrated. It asks
  for the evidence: a `/sdd-compile` brief with a `READY` verdict (the `READY (manual items: n)`
  form counts), or the `Verified:` lines themselves. Ticked boxes with no recorded run are not
  evidence; it names the criteria that lack it and stops. If steps are still open, it says so
  and lets you decide.
- **No plan beside the spec — and none in the archive?** It asks why and records the answer in
  the spec. A deliberate fast path is fine; a forgotten plan is not. (`Baseline` specs need no
  plan at all.)
- **A change that invalidates an `Implemented` spec** sets that spec to `Deprecated` and names
  its successor. A `done/` folder that contradicts the repository is worse than an empty one.
  The archived plan stays frozen; the abandonment note lands as a dated line in the spec's
  `## Plan history`.

**Moves go move-first, edit-second.** An edit made before the move leaves a dirty editor
buffer at the source path, and its next "save all" resurrects the file there — the repeatedly
observed duplicate mechanism. So `git mv` first, one command per file, so the move is staged
atomically; every metadata edit afterwards, at the destination path. No git repository, or the
files untracked because no commit exists yet? It moves on the file system, says so, and
proposes the missing baseline commit — without one, plan baselines, scope checks and this
command's own final check all run blind.

**The final check is the very last action of the run.** After every edit and save it lists the
source folders on the file system and verifies the moved files are gone; where a HEAD exists,
`git status --short` must additionally match the expected renames and edits. Anything else —
especially a moved file back at its source path — stops the run. And the hand-off always
warns: a still-open editor tab or a pending edit-review buffer of a moved file recreates it at
the old path on the next "save all" — close or accept those now, and run `/sdd-overview` once
afterwards; its duplicate warning is the re-check this command cannot perform after it ends.

It always updates `.memory-bank/activeContext.md` when a spec becomes active or is completed:
`## Active Spec` is set or cleared, `Current phase` and `## Next` are refreshed — and on the
`done/` move it resets to the skeleton, with one completion line linking spec and archived plan.

These rules are deliberately restated inside the command body — see
[Design Decisions](Design-Decisions#the-documented-exceptions).

---

## `/sdd-style-update`

**Argument hint:** `[preference]` (or list several)

Captures coding-style preferences into the *Style & Output Preferences* section of `AGENTS.md`
— the only place they live. It normalises each preference into a short bullet, groups it by
category (Comments, Naming, Formatting, Framework Conventions, Testing, …), applies it
immediately, and shows you the updated bullets.

```text
/sdd-style-update no comments in generated code, prefer file-scoped namespaces, avoid LINQ in hot paths
```

You rarely need to run this explicitly: the constitution already instructs the assistant to
capture any style preference you state in passing — *"no comments"*, *"rewrite this without
LINQ"*, *"use expression-bodied members"* — and append it here on its own. Use the command when
you want to state several at once, or reorganise what is already there.

---

## `/sdd-featherspec-update`

**Argument hint:** `[check | target version]` *(optional — default: latest)*

Checks the installed FeatherSpec version and updates the template wiring safely from a newer
release. `check` reports the version only and writes nothing; a version like `1.3.0` targets
that release; nothing means the latest release.

**The safety model in short.** It fetches your base version and the target as real trees into
`.sdd-update/` and classifies every file by a three-way comparison — base, target, yours —
then previews everything before anything is written. Conflicts are asked, never assumed
(keep mine · take template · merge · review manually · rename mine), a backup branch
`featherspec-backup/pre-<target>` is your rollback, and the version stamp moves **last**, so
an interrupted run resumes cleanly from its files.

Since 1.10.0 it also names a key in your settings block that the target release does not
declare — a typo, a key a release renamed, a hand-edit leftover — together with the key it
resembles, and asks: rename, remove, or keep. It never fixes or drops one in silence.

After an update that added prompt files, **VS Code needs a full restart** to discover them
(Claude Code does not). Full walkthrough: [Updating & Versioning](Updating-and-Versioning).

---

## `/sdd-clean`

**Argument hint:** `[focus file]` *(optional — default: everything in scope)*

Persistent markdown is a paid resource: every line loads into future context windows. This
command keeps the Memory Bank and the curated architecture maps at *as little as possible,
as much as necessary* — and it is the only place cleanup happens; other commands may
recommend it, never perform it as a side effect.

**What it checks, per file and in order:** misplaced content (moved to its declared home,
not deleted) · duplicated knowledge (one canonical home) · stale claims — every named path,
script or command is verified with a cheap check (path exists, script is in the manifest),
and the spot-checked items are **listed in the cleanup plan**, because "nothing to verify" is
itself a claim that needs a list behind it; git history is the archive · inventories
rediscoverable from the code in seconds · finished episodes lingering in `activeContext.md` ·
verbosity that adds no meaning · the file's own size budget · text that contradicts a
constitution invariant — a plan file described as deleted, a "preference" that is not a
bullet in `AGENTS.md` — which is a finding, never a fact to preserve: corrected inside this
command's write scope, reported with the quote outside it. It judges semantic usefulness,
not raw size.

**What it never does:** remove architectural decisions, constraints, business rules,
security requirements, conventions or non-obvious knowledge just to save tokens — unsure
means keep and list for your review. Snapshot drift hands over to
`/sdd-architecture-update`'s gate; specs and plans get report-only findings.

**How it runs:** analyze → present the cleanup plan with an estimated token count
(tokens ≈ bytes ÷ 4, stated as an estimate) → one yes for the listed edits, every uncertain
item asked individually → apply by replacing and consolidating, never appending → validate
and report before/after tokens with the reduction. Re-running after a cleanup is safe:
already-optimized files are left untouched.
