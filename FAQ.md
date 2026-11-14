# FAQ

### Do I need to install anything?

No. FeatherSpec is Markdown and folders. No CLI, no Node or Python package, no build step, no
dependencies, no lock file. You copy files into a repository and open it in your assistant.

### Does it work with tools other than Claude Code and GitHub Copilot?

Partly, and it degrades gracefully. `AGENTS.md` is a widely-adopted convention, so most agentic
tools will read the constitution. The `/sdd-*` commands depend on each tool's own slash-command
mechanism — if your tool has one, add a loader for it the way `.github/prompts/` does for
Copilot; the workflow bodies themselves are plain Markdown with no tool-specific syntax. That is
deliberate: see [Design Decisions](Design-Decisions#deliberate-constraints-in-the-shared-bodies).

### Why are there no skills?

Both tools read every skill's `name` and `description` up front so the model can decide to load
it — which means thirteen workflow descriptions in the system prompt of every request. These
workflows have side effects and should run only when you type them, so they are *commands*
instead. Full reasoning: [Design Decisions](Design-Decisions#no-skills-on-purpose).

### Can I use it in a language other than English?

Yes. `/sdd-setup` asks for your documentation language first and stores it as `DocLanguage` in
`AGENTS.md`. From then on every interview, report, spec, plan and Memory Bank file is written in
that language. FeatherSpec's own wiring stays English.

### Do I have to use both tools?

No. Using one costs you nothing — the other tool's entry points are a handful of one-line files.
If you want them gone entirely, [Committing to One Tool](Committing-to-One-Tool) has the
mechanical conversion.

### How is this different from just writing a good prompt?

A prompt is gone when the session ends. A spec, a plan and a Memory Bank are files in your
repository: reviewable in a pull request, readable by your teammates, resumable next week, and
usable by a different assistant. The traceability table also gives you something a prompt never
can — when a requirement changes, you can see which steps, which code paths and which tests that
change reaches, before you edit anything.

### Does this make me faster?

Probably not on day one, and the honest framing matters here. Spec-driven development is a
**variance-reduction** technique, not a velocity technique: fewer confident wrong turns, a
written record of why the code looks the way it does, and a chain from every acceptance
criterion to the test that decides it. Trust your own measurements over your own impressions —
developers are documented to be quite bad at estimating this, in both directions.

### Do I have to do all this for a typo?

No, and doing so would be a mistake. `AGENTS.md` says *work spec-first for anything that changes
behaviour* — deliberately not *always* — and documents a fast path for changes smaller than the
spec that would describe them. The only rule is that the assistant **says** it is taking the
fast path, so you can disagree.

A workflow that demands three Markdown files for a config value teaches people that the workflow
is theatre, and then they stop using it for the changes that actually needed it.

### Why is `/sdd-clarify` a separate command instead of a better interview?

Because the context that produced an ambiguity is structurally the worst placed to find it.
`/sdd-specify` checking its own output is a reviewer grading its own homework — it fills the gap
from the conversation it just had, which is exactly what makes the gap invisible. `/sdd-clarify`
reads the spec cold, with no conversation history, and that is its only real advantage. It also
deliberately **lists** problems instead of resolving them: a model asked to resolve an ambiguity
resolves it silently with whatever is statistically plausible.

### If `/sdd-clarify` must not resolve anything, why does it offer a walkthrough?

Because the two happen in order, and the second is yours. The lists are finished before a
single option is shown, so nothing can be hidden by being answered. Only then, and only on your
yes, does it go through the findings one at a time — with options, and with a recommendation
only where the spec, the constitution, the Memory Bank or the code supports one. You decide
each; what you skip stays open in the spec's *Open points*; nothing you did not confirm is
written. The failure the command guards against is *silent* resolution — a decision you made
out loud is the opposite.

### Why does `/sdd-compile` read the code when the tests are green?

Because a green test proves that the code does what the *test* says — not what the *spec* says.
When an agent writes code and test together, the test confirms the code; if the rounding rule
was implemented the wrong way round, the test expects the wrong value and passes. Since 1.9.0
the readiness brief therefore reads the code each traceability row names against the criterion's
wording and runs the cases the spec itself states — its examples, its edge cases, the boundaries
its rules name. A stated case the code fails marks the criterion pending, with the command and
its output as the counterexample. Only stated cases count: inputs the spec never mentions are
findings, never verdict material, so the same code gets the same verdict on every run.

This is not a separate review command on purpose. The check applies to every spec, every time,
so it belongs in the gate everyone already runs before `done/` — an optional command gets
skipped, a gate does not. It is also compile's own question, asked of the code instead of the
tests: is the evidence valid? Generic code review — smells, style, structure — stays with the
review tools your assistant already ships; what FeatherSpec adds is what only FeatherSpec can:
the spec.

### Does the assistant follow this automatically, or do I have to type commands?

Both. The constitution in `AGENTS.md` is loaded in every session, so the spec-first behaviour,
the style preferences and the automatic architecture/memory sync apply without you asking. The
`/sdd-*` commands are the explicit workflows — they never fire on their own, by design.

### What if my spec turns out to be wrong halfway through?

Change the spec, then run `/sdd-plan` again. It detects that the spec changed (Mode C), reads the
traceability table in reverse, and reports which steps and which files the change reaches
*before* editing anything. New steps get appended; existing step IDs are never renumbered,
because they are referenced from commits and reports.

### Where did my plan go when the spec moved to `done/`?

Into `.specs/plan-archive/`, frozen and stamped with its completion date —
`0007-user-login.2026-08-27.plan.md`. The spec in `done/` links it (`**Plan:**` line plus a
`## Plan history` list), so nothing is lost — and nothing is deleted: *a plan file is never
deleted* is a constitution invariant, not a housekeeping preference. Reactivating a done spec
moves the spec alone; `/sdd-plan` then writes a fresh plan — one frozen plan per iteration. A
plan still sitting beside a `done/` spec is pre-1.5 legacy and gets archived in passing.

### Can it write specs for code that already exists?

Yes — since 1.8.0 that is [`/sdd-reverse-specify`](Commands#sdd-reverse-specify): point it at a
file, a folder, a symbol or a technical plan, or let `/sdd-setup` offer it after the
architecture scan. It reconstructs behaviour as evidence-backed *candidates*, asks you about
the doubts first, and turns what you confirm into a normal `Baseline` spec. It deliberately
does not document a whole repository in one go: you pick the capabilities worth
reconstructing, the rest waits on a worklist at no cost. Why that restraint matters:
[Adopting an Existing Codebase](Adopting-an-Existing-Codebase#reverse-specification).

### Can I add my own commands?

Yes — two Markdown files, no registration. See
[Extending FeatherSpec](Extending-FeatherSpec#add-a-command).

### Working through a plan used to take forever. What changed in 1.10.0?

Two things, both in the bookkeeping. Steps are now behaviour slices of typically three to five
acceptance criteria instead of one or two, so a feature has five steps where it had eleven. And
a finished step costs one edit — its checkbox with the `Verified:` result; traceability,
handoff and `activeContext.md` follow in one pass when a stage ends. On our benchmark feature
the implementation phase took about 30 % less time (median 204 s against 294 s; three runs
each, one model, a small project), with the same hidden acceptance tests passing. Nothing was removed from the checks: the quality gate before every tick, the
recorded run behind every tick and the TDD stop are where they were. Existing plans keep working; a plan
without a `## Stages` section treats every step as its own stage.

### Can several agents work on the same plan?

Yes, since 1.10.0 — subagents in your tool, a second session, another tool or model, a git
worktree — and without any server. `/sdd-plan` marks independent steps with `‖` on its own; the main session
stays the only writer of the plan, the dashboard and git, and each worker hands back one small
return note. It pays for large, separate slices, not for a small feature.
[Parallel Work](Parallel-Work) has the steps for each tool.

### Do I have to link specs to a tracker?

No. `/sdd-setup` asks once, `none` is the default, and with `none` you never see a ticket
question, a ticket line or a tracker mention — the feature costs one line in `AGENTS.md`. Teams
with Jira or GitHub Issues switch it on with a single answer: [Issue Tracker Link](Issue-Tracker-Link).

### What if someone moves the ticket on the board?

Since 1.10.0 that is noticed instead of overwritten. `/sdd-lifecycle` reads the ticket before
it writes; `/sdd-overview` offers to compare all linked tickets. A difference is named and you
decide — the board never moves a spec by itself, because a ticket marked "Done" says nothing
about acceptance criteria. Details: [Issue Tracker Link](Issue-Tracker-Link#drift-the-board-moved-without-the-spec).

### Why does FeatherSpec not ship Jira or GitHub API knowledge?

Because it ages. Endpoints move, payload formats change, and every such change would become a
FeatherSpec update for everyone. Instead the agent uses whatever your tool already has — `gh`, the
GitHub or Atlassian MCP server, or your tracker's own — and FeatherSpec only says *what* to do
with a ticket, never *how* to call an API.

### How do I update to a new FeatherSpec version?

Run `/sdd-featherspec-update` (optionally naming a target version; the default is the latest
release). It compares three real states of every file — the template version you started from,
the target, and your copy — and whatever that comparison cannot prove is asked, never assumed;
your Memory Bank, specs and customizations are provably untouched, with a backup branch as
rollback. The full walkthrough is in [Updating & Versioning](Updating-and-Versioning).

### How do I know which FeatherSpec version I'm on?

Run `/sdd-featherspec-update check` — it never writes. Projects adopted from 1.2.0 onward carry
a `FeatherSpecVersion:` stamp in `AGENTS.md`'s managed settings block; older projects have no
stamp, so `check` *estimates* the version from feature probes and says so.

### Does versioning break the no-install claim?

No. FeatherSpec is still Markdown only — releases are annotated git tags, the updater is a
command like any other, and the only version metadata is one line in `AGENTS.md`.

### Why is Claude Code's auto memory disabled?

It is a machine-local note store your teammates never see and Copilot cannot read — effectively a
second, invisible Memory Bank. FeatherSpec keeps one visible source of truth. Set
`"autoMemoryEnabled": true` in `.claude/settings.json` if you want it back.

### Is `.claude/settings.local.json` supposed to be missing?

Yes. It is git-ignored on purpose — Claude Code writes it when you grant a permission with
*"don't ask again"*, so it is personal to your machine. Anything the team should share goes in
`.claude/settings.json`. See [Configuration](Configuration#shared-vs-local-claude-settings).

### How big should `activeContext.md` get?

Two screen pages, maximum. It is a handoff context, not a changelog. If it outgrows that, the
surplus belongs in a more permanent file — [Memory Bank](Memory-Bank#what-does-not-belong-in-it)
has the table of where each kind of content goes.

### Where do I report a problem?

<https://github.com/GregorBiswanger/featherspec/issues>
