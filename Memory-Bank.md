# Memory Bank

The Memory Bank lives in `.memory-bank/` and is the version-controlled source of truth for
project context. It is what separates SDD from a chat session: close the tool, come back next
week, switch to the other assistant — the context is still there, in Markdown, in your
repository, reviewable in a pull request.

Four files:

| File | What belongs in it |
| --- | --- |
| `projectbrief.md` | mission, primary users, success criteria |
| `systemPatterns.md` | architecture decisions, patterns and knowledge records (long-lived) |
| `techContext.md` | stack, constraints, build/run/test info |
| `activeContext.md` | current focus, active spec, recent changes, decisions in flight, blockers, next steps, validation state |

They are written in `DocLanguage` (see [Configuration](Configuration#doclanguage)), kept
concise, factual and actionable.

**Somebody has to read them.** `AGENTS.md` instructs the assistant to open
`.memory-bank/activeContext.md` before continuing existing work — it names the active spec and
its plan, which are read next. `/sdd-specify`, `/sdd-plan` and `/sdd-compile` all list it among
the files they load. That sounds obvious until you notice how many memory systems are written
faithfully and retrieved by nobody: a memory with no reader is just a diary.

## `activeContext.md` — the one with a hard rule

**It stays under two screen pages.** It is a working and handoff context, not a changelog and
not a second spec. It must answer in 30 seconds: *what are we working on, which spec is
authoritative, what was recently decided or changed, what is next, and what does the agent need
to know right now?*

### Structure

```markdown
Last updated: <date>
Current branch: <branch>
Current phase: specify | plan | act | idle

## Now
One sentence: the current goal of this session or work track.

## Active Spec
Link to the relevant spec file(s), current task ID, acceptance criteria in focus.

## Changed Recently
Only actual changes since the last update: files/modules affected, tests/checks run.

## Decisions in Flight
Short-lived decisions not yet permanent enough for systemPatterns.md.

## Blockers / Questions
Open items blocking progress.

## Next
Numbered, concrete, immediately actionable steps.

## Validation
Current test/check status: done, pending, known issues.
```

### One transient guest: return notes

Since 1.10.0 a second kind of file may lie beside it for a short while:
`activeContext.<spec number>-<step ID>.md`, at most 15 lines. It is the **return note** of a
[parallel worker](Parallel-Work) — status, files, the `Verified` line. Workers never edit
`activeContext.md` itself; the main session reads their notes, integrates them and deletes
them. A return note that is still there means parallel work came back and is not integrated
yet; `/sdd-overview` reports it.

### Update by replacement, not accumulation

The size rule holds because the file is written by replacement, not by appending:

- **Changed Recently** holds at most ~6 bullets — a new entry evicts the oldest. Slice-level
  detail lives in the plan; this file links, it does not chronicle.
- **Validation** states the current result and replaces the previous line — never a series of
  dated near-duplicates.
- When a spec reaches `done/`, the file resets to its skeleton: `Current phase: idle`, no
  active spec, one completion line with real markdown links to the `done/` spec and its
  archived plan, and a fresh **Next**. History lives in git and the archived plan, not here.

### When to update it

1. At the end of each relevant coding session.
2. After an important decision.
3. After a phase transition (specify → plan → act → idle) or a lifecycle move (backlog → active → done).
4. Before a context reset or a new agent session.
5. After a bugfix with regression risk.
6. **Always** when switching from one active spec to another.

**Refresh the `Last updated` line every single time.** A date set once and never touched again
is worse than no date at all: it makes a stale file look current, and `/sdd-compile` compares
that line against your newest commit to tell you when the code moved and the Memory Bank did not.

`/sdd-lifecycle` updates it automatically whenever a spec becomes active or is completed.

### What does *not* belong in it

If `activeContext.md` is growing past two pages, the surplus belongs somewhere more permanent:

| Content | Correct place |
| --- | --- |
| Full requirements | the spec under `.specs/` |
| Full technical design | the spec, or `systemPatterns.md` |
| Full task list | the spec's `.plan.md` file |
| Long-term architecture decisions | `systemPatterns.md` |
| Tech stack, setup, dependencies | `techContext.md` |
| Project vision, goals, scope | `projectbrief.md` |
| Historical progress over weeks | nowhere — that is what git history is for |
| Stale todos | delete them, or move the live ones to the plan's `Notes:` |

**Do not duplicate. Link and summarise.** And never route content into a file this template does
not declare: the Memory Bank is these four files, and a spec's only companion beside it is its
`.plan.md` — completed iterations live frozen in `.specs/plan-archive/`.
An invented fifth file is one no command reads and no command syncs — an invisible second memory
store, which is precisely what `autoMemoryEnabled: false` exists to prevent.

## `systemPatterns.md` — knowledge records

*Since 1.6.0.* Below the decisions and patterns, a scanned project grows a `## Knowledge
records` section. Each record is one small YAML block, and it keeps two things apart that
prose blurs: **what the system does**, and **why it was meant to**.

```yaml
fs-knowledge:
  id: arch-outbox-003
  observation:
    statement: "Order events go to an outbox table inside the business transaction."
    evidence:
      - src/infrastructure/outbox/OutboxDispatcher.ts
  rationale:
    state: unknown
    candidates:
      - {statement: "So delivery survives a broker outage.", source: ".specs/done/0001-baseline.md:16"}
```

The observation always names at least one path, so anyone can check it. The rationale has
exactly two states:

- **`decided`** — a source states it, and the record names that source: an ADR, a requirement
  document, or your own confirmation during a workflow (`provenance: {type, source|role,
  confirmedAt}`).
- **`unknown`** — nothing trusted states it. This is a normal, permanent, useful state. It is
  what the assistant writes instead of a guess.

Three things never become a reason: model inference, a code comment, and FeatherSpec's own
earlier output. A comment or a README that *does* explain something is kept as a
`candidate` with its exact source, so the next person can confirm it cheaply — but a candidate
is never promoted on its own. When two trusted documents disagree, both go under `conflict`
and neither is chosen; that is a question for a human, not a tie-break for an agent.

**Why the strictness.** An invented reason is worse than no reason: it is confident, it reads
like documentation, and every later session inherits it as a constraint. The cost of "unknown"
is one honest gap; the cost of a plausible guess is a decision made on a fiction.

**When you are asked.** Almost never. Unknowns sit quietly until a change actually turns on
them — when the repository cannot settle a constraint and two options would genuinely differ,
or when a security, compliance or data-integrity guarantee might change. Plus one bundled,
declinable offer at the end of a scan. "Later" is always a complete answer, and it is
recorded with a date.

**Existing projects change nothing.** Records appear only where a scan writes them; a project
without them never loads the rule, and old notes are never rewritten or reclassified. Nothing
gains trust by having been stored.

## Automatic sync

The constitution requires the assistant to update these files *in the same change set* as the
code whenever it notices — or causes — architecture-relevant drift.

`activeContext.md` follows the plan's rhythm (since 1.10.0): it is refreshed **whenever plan
work stops** — a stage ends, a blocker appears, or "done" is about to be reported — not after
every single step. The tick in the plan is the per-step record; the dashboard is brought level
in one pass with the traceability rows and the handoff.

**Triggers:** new, removed or moved **source** modules and projects · new top-level folders ·
new or changed entrypoints · build and deploy pipeline changes · boundary changes between
modules or layers · new architectural decisions or constraints · new user-stated coding style
guidelines (which go to *Style & Output Preferences* in `AGENTS.md` instead).

Writing a spec, a plan or a Memory Bank file is **not** a trigger — otherwise every `/sdd-specify`
run would kick off a drift check on a Markdown file in `backlog/`.

**Sync targets:** the `architecture:` snapshot in `AGENTS.md` · `systemPatterns.md` ·
`activeContext.md` (a "Changed Recently" and a "Next" entry).

The snapshot is **proposed, then written after you confirm** — there is exactly one gate for
that write, and `/sdd-architecture-update` is the command that performs it. An earlier version
of these rules let obvious drift be written immediately while the command asked first, which
meant the same change resolved differently depending on which file happened to be in context.
One action, one autonomy level.

## Why not Claude Code's auto memory?

`.claude/settings.json` sets `"autoMemoryEnabled": false` on purpose. Claude Code's auto memory
is a machine-local, per-repository note store — effectively a second, invisible Memory Bank that
your teammates never see and your other assistant cannot read. This template keeps exactly one
visible source of truth.

To re-enable it, set it to `true` or remove the key. Copilot ignores the setting entirely. See
[Configuration](Configuration#auto-memory-is-off-on-purpose).

## Keeping it lean

Memory Bank files only earn their keep while they stay short, current and non-redundant —
every line here loads into future context windows. When they have grown past their purpose
(finished episodes in `activeContext.md`, duplicated facts, stale claims, verbose prose),
run [`/sdd-clean`](Commands#sdd-clean): it analyzes every file against its declared purpose,
previews a cleanup plan with an estimated token reduction, compacts semantically behind one
gate, and always preserves decisions, constraints and conventions. `/sdd-architecture-update`
recommends it when it notices visible growth — it never cleans up on its own.
