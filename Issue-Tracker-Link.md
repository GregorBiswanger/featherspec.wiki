# Issue Tracker Link

**Since 1.7.0.** Your spec stays the source of truth — and your Jira board or GitHub Issues stay
the window your team looks through. FeatherSpec links the two with one line, two offers and zero
tracker knowledge of its own.

> Solo developer? Answer the last wizard question with `none` and you will never read about
> tickets again. This page is for teams whose work is tracked somewhere.

## What it does

| You do | FeatherSpec does |
| --- | --- |
| Finish a spec with `/sdd-specify` | asks "Create a ticket for this spec?" — a yes creates the ticket from the spec's title, goals and acceptance criteria and writes `**Ticket:** KAN-4` into the spec header |
| Move it with `/sdd-lifecycle … active` | proposes *move → `active/` + KAN-4 → In Progress?* — one yes covers both |
| Start implementing via `/sdd-plan` | the start signal moves the spec and asks for the same transition |
| Finish with `/sdd-lifecycle … done` | proposes *move → `done/` + KAN-4 → Done?* plus a one-line completion comment |
| Reactivate or deprecate | back to In Progress, or closed with a comment naming the successor |
| Someone moves the ticket on the board | `/sdd-lifecycle` reads the ticket before it writes and names the difference; `/sdd-overview` offers to compare all tickets (since 1.10.0) |

Every network write sits behind the Ask-first gate: the tool acts only after your yes. A tracker
that is down, a missing login, a wrong project key — none of that stops the SDD flow. The spec is
finished anyway, and the failure is recorded in its *Open points* as
`Ticket: pending — <reason>` (or `Ticket sync: failed — <reason>` on a move) so you can pick it
up later. A no leaves the spec untouched.

The whole link is one optional header line beneath `**Plan:**`:

```markdown
**Status:** In Progress
**Plan:** [0001-split-tip.plan.md](../plans/0001-split-tip.plan.md)
**Ticket:** KAN-4
```

Set it by hand to link a spec to a ticket that already exists — `/sdd-lifecycle` picks it up on
the next move. On GitHub the id is `#42`, and the agent may write it as a link.

## Switch it on

Run `/sdd-setup` (or re-run it in an existing project). Its last question:

> Where do tickets for this project live — GitHub, Jira, another tracker, or nowhere?

The answer becomes one line in the managed settings block of `AGENTS.md`:

```yaml
IssueTracker: jira # none | github | jira | <other> — set by /sdd-setup
```

For Jira or any other tracker the wizard also asks for the project key (`KAN`, `PROJ`, …) and
records it in `.memory-bank/techContext.md`. That is the entire configuration. No login, no
token, no URL — and nothing is verified live during setup.

Projects that update from an older version receive the line through
`/sdd-featherspec-update` as a slot edit you confirm individually; it arrives as `none`.

## Connect your tracker

FeatherSpec ships **no tracker API knowledge**. The agent uses whatever your tool already has, so a
changed Jira endpoint or a new GitHub API version is never a FeatherSpec update. Pick your row:

| Tracker | Claude Code | GitHub Copilot (VS Code) |
| --- | --- | --- |
| **GitHub Issues** | `gh auth login` — the agent uses the `gh` CLI. Or add the GitHub MCP server if you prefer. | Nothing to do: the GitHub MCP server is built into agent mode. |
| **Jira Cloud** | `claude mcp add --transport http --scope user atlassian https://mcp.atlassian.com/v1/mcp`, then `/mcp` → *atlassian* → Authenticate. | Install the Atlassian MCP server from the Extensions view (one click), sign in when prompted. |
| **Linear, Azure DevOps, YouTrack, …** | Add the tracker's own MCP server (`claude mcp add …`). | Add it from the Extensions view or `mcp.json`. |

Use `--scope user` in Claude Code so every project on your machine sees the server. The official
Atlassian server authenticates with OAuth and respects the permissions your Jira account already
has — the agent cannot do anything you could not do yourself.

A quick check before the first spec: ask your agent "show me the open issues in KAN". The answer
must come from the tracker's tools, not from memory.

## What a move looks like

From a real Jira run (German locale, so the status names are *Zu erledigen*, *In Bearbeitung*,
*Erledigt* — the agent resolves transition ids at runtime, whatever they are called):

> **Agent:** Move → `done/` + KAN-5 → Done? One yes covers all of it: the spec moves, the plan is
> archived, the ticket transitions to *Erledigt* with the comment "Implemented — spec 0002 moved
> to done."
>
> **You:** yes

GitHub Issues have no status field. There, *In Progress* is a one-line comment on the issue,
*Done* closes it, reactivation reopens it — the agent never invents labels.

## Drift: the board moved without the spec

**Since 1.10.0.** Between two SDD sessions the tracker is where reality changes: a colleague
closes a ticket after a meeting, a product owner reopens one. Before 1.10.0 the next move
wrote its transition over whatever was there. Now the remote state is read first — and
reported as a finding, never acted on by itself.

**In `/sdd-lifecycle`.** You say yes to *move → `active/` + KAN-4 → In Progress?* as before.
That yes covers one read of the ticket; it happens before anything moves:

| The ticket is | The agent |
| --- | --- |
| already in the target state | says so and skips the redundant transition — no double "Done", no second comment |
| ahead of the spec ("Done" while the spec is `In Progress` or `Draft`) | names it and asks again before going on. A hint, never evidence: it proposes `/sdd-compile`, and a move into `done/` stays gated on it |
| behind, or reopened | makes the normal transition; a reopened ticket also brings the reactivation proposal |
| unreadable | treats drift as unknown and proceeds as before; a failing write is recorded in *Open points* |

From a test run — the spec was still `Draft`, the issue had been closed after a meeting:

> **Agent:** I have not moved anything yet, because the ticket does not match the spec. #15 is
> already closed ("Done per team meeting"), but nothing of it exists in the code. A closed
> ticket does not prove the work is done, so I will not overwrite it silently. How shall I go
> on — move and reopen #15, move and leave the ticket closed, or stop and clarify first?

**In `/sdd-overview`.** When specs carry a `**Ticket:**` line, the report ends with one offer:
*Compare the N tickets with the tracker? (read-only, network)*. On a yes you get one line per
ticket whose state differs from the spec's — `spec: In Progress · tracker: Done —
/sdd-lifecycle proposes the next move` — and nothing about the ones that match. It asks first
because reading the tracker is a network command, and those are Ask-first in the constitution
— a Non-negotiable, so no preference bullet switches the question off.

What it does not do: no polling, no webhook, no two-way sync, no new setting. Drift is checked
when a command runs, and the spec stays the source of truth. The idea and the first
implementation came from Michael Schmitz ([#20](https://github.com/GregorBiswanger/featherspec/issues/20),
[#23](https://github.com/GregorBiswanger/featherspec/pull/23)).

## Teams that want every change synced

The two offers above cover the explicit lifecycle moves. If your team wants the ticket updated on
*every* status change — including edits to the `**Status:**` line outside `/sdd-lifecycle` — add
one bullet to *Style & Output Preferences* in `AGENTS.md`:

```markdown
- **Ticket sync: on every spec status change, transition the linked ticket** — not only on
  lifecycle moves.
```

That bullet costs only the projects that want it. Everyone else pays exactly one line of context.

## Limits, on purpose

- No ticket is created without a yes, no transition runs without a yes.
- Plans are never mirrored into the tracker — the plan is the developer's document.
- A missing `**Ticket:**` line means "no ticket": nothing is looked up, nothing is guessed.
- Ticket bodies are written once at creation; later spec edits do not rewrite the ticket.
- FeatherSpec does not read tickets *into* specs. The spec is written from the interview, the
  ticket from the spec — never the other way round. The drift check reads a ticket's *state* to
  compare it, nothing more.
- The board never moves a spec. A ticket marked "Done" is a hint to run `/sdd-compile`, not a
  reason to move the spec to `done/`.

## See also

- [Configuration → `IssueTracker`](Configuration#issuetracker)
- [Commands → `/sdd-specify`](Commands#sdd-specify), [`/sdd-lifecycle`](Commands#sdd-lifecycle)
  and [`/sdd-overview`](Commands#sdd-overview)
- [Specs and Plans](Specs-and-Plans) for the header line
- [Updating & Versioning](Updating-and-Versioning) for how the setting reaches older projects
