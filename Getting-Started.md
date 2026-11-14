# Getting Started

FeatherSpec is not a program. There is nothing to install, nothing to build, and no
dependencies. Getting started means getting the files into a folder and opening that folder in
your assistant.

## 1 · Get the template

Three ways, pick one:

**Use this template (recommended for a new project)**

Click [Use this template](https://github.com/GregorBiswanger/featherspec/generate) on GitHub.
You get a fresh repository with no shared history.

**Clone — works everywhere, no extra tooling**

```bash
git clone https://github.com/GregorBiswanger/featherspec.git my-project
cd my-project
```

You now have this repository's full commit history and a remote pointing back here. Neither is
needed for updates — those come through [`/sdd-featherspec-update`](Updating-and-Versioning),
which fetches release trees itself. For a project of your own, drop them and start clean:

```bash
rm -rf .git
git init
```

On Windows PowerShell that first line is `Remove-Item -Recurse -Force .git`.

**degit — files only, needs Node.js**

`degit` downloads the current file state and nothing else: no commit history, no `.git` folder,
no remote to detach. It does the same job as clone-then-reset in one line — but it needs Node.js
on your machine, so it is a convenience, not the baseline.

```bash
npx degit GregorBiswanger/featherspec my-project
cd my-project
git init
```

**Adding it to an existing project?** Copy `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.github/prompts/`,
`.github/instructions/`, `.github/agents/`, `.vscode/settings.json`, `.specs/` and
`.memory-bank/` into your repository,
plus the template's `.gitignore` entries (the local-settings block, `.sdd-scan/` and
`.sdd-update/`). If you
already have an `AGENTS.md`, merge FeatherSpec's sections into yours rather than replacing
it — it is the single source of truth for both tools. The full brownfield path — including the
deep architecture scan, up to enterprise-size repositories — lives in
[Adopting an Existing Codebase](Adopting-an-Existing-Codebase).

## 2 · Open it in Claude Code

```bash
cd my-project
claude
```

- `CLAUDE.md` is one line — `@AGENTS.md` — so the constitution loads at session start, every
  session.
- Type `/` and the thirteen `sdd-` commands appear. Claude Code discovers new files in
  `.claude/commands/` without a restart.
- Nothing else is needed. `.claude/settings.json` ships with the template and is
  version-controlled.

## 3 · Open it in GitHub Copilot (VS Code)

1. **Open the project folder itself** in VS Code — not a parent folder. Slash commands are
   discovered from the workspace root, so opening one level too high makes them disappear. This
   is the single most common setup mistake.
2. Open Copilot Chat: <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd> + <kbd>I</kbd>.
3. Switch the chat to **Agent** mode. The workflows read and write files, which only agent mode
   can do.
4. Optionally pick the **SpecDrivenAgent** persona from the agent dropdown
   (`.github/agents/SpecDrivenAgent.agent.md`).
5. Type `/` and confirm you see `sdd-setup`, `sdd-specify`, `sdd-clarify`, `sdd-plan`,
   `sdd-compile`, `sdd-lifecycle`, `sdd-featherspec-update`, and the rest.

Missing? **Restart VS Code completely** — not just a window reload. If they are still missing,
see [Troubleshooting](Troubleshooting).

`AGENTS.md`, `.github/prompts` and `.github/agents` are default locations in VS Code, so a
fresh clone works as-is. The rules under `.claude/rules` are the one thing VS Code cannot read
as instruction files, so eight thin loaders in `.github/instructions/` point at them — the rules
themselves stay single-source. The shipped `.vscode/settings.json` restates it all explicitly
so the setup survives a changed default:

```json
{
  "chat.useAgentsMdFile": true,
  "chat.useClaudeMdFile": false,
  "chat.instructionsFilesLocations": { ".github/instructions": true, ".claude/rules": false },
  "chat.promptFilesLocations": { ".github/prompts": true },
  "chat.agentFilesLocations": { ".github/agents": true, ".claude/agents": false },
  "github.copilot.chat.tools.memory.enabled": false
}
```

`chat.useClaudeMdFile` is deliberately **off**: Copilot reads `AGENTS.md` natively, so the
one-line import file would be redundant for it. `.claude/agents` is off too: that folder holds
the scouts and the parallel worker in Claude dialect, and VS Code reading it would surface
duplicates with an unrestricted tool set — their VS Code twins live in `.github/agents/`.
`github.copilot.chat.tools.memory.enabled: false` is the Copilot counterpart of
`autoMemoryEnabled: false` — one visible Memory Bank, no invisible local one. See
[Interop Matrix](Interop-Matrix).

## 4 · Run `/sdd-setup` once

```text
/sdd-setup
```

The wizard:

1. **Asks for your documentation language first.** Answer `English`, `Deutsch`, `Français`, or
   anything else. It is stored as `DocLanguage` in `AGENTS.md` and governs the language of your
   Memory Bank, your specs and your project README from that point on. FeatherSpec's own wiring
   stays English. Everything before this question is at most two English sentences; the full
   SDD orientation follows after your choice, in the language you chose.
2. **Asks whether this is a new project or existing software**, stating its guess first.
   Existing software routes into the deep architecture scan (see below); a new project
   continues here.
3. Asks about project name, primary users, tech stack, architecture style, entrypoints and
   coding preferences — and agrees two working agreements with you: a **quality gate** (the
   exact commands that run after every completed implementation step, looped until zero
   warnings and errors) and a **TDD working mode**, where a strict default is presented for
   you to accept or change, not asked as a quiz. Its last question is where your tickets live
   (GitHub, Jira, another tracker, or nowhere — the default); see
   [`IssueTracker`](Configuration#issuetracker).
4. Seeds `.memory-bank/projectbrief.md`, `techContext.md`, `systemPatterns.md` and
   `activeContext.md` in that language.
5. Captures a first `architecture:` snapshot in `AGENTS.md` from the actual folder layout, and
   asks you to confirm anything it had to assume.
6. Records your stated style preferences under *Style & Output Preferences* in `AGENTS.md`.
7. Proposes a baseline commit if the repository has none — later plan baselines and safe
   lifecycle moves depend on one; the git write itself waits for your yes.

You only run this once per repository.

Adopting an existing codebase? Answer **existing software** at the wizard's project-mode
question — it routes into a deep architecture scan that builds the snapshot from your code;
the walkthrough lives in [Adopting an Existing Codebase](Adopting-an-Existing-Codebase).

## 5 · Verify what actually loaded

Worth doing once, so you trust the setup later.

| Tool | How |
| --- | --- |
| Claude Code | `/context` — shows the loaded memory files and their sizes |
| Claude Code | `/memory` — inspect and edit what is in memory |
| VS Code Copilot | Right-click in the Chat view → **Diagnostics** — lists every loaded agent, skill and instruction file with its load status |

You should see `AGENTS.md` loaded in both.

## The loop, in one line

`/sdd-specify` → `/sdd-clarify` → `/sdd-plan` → **read the plan** → implement → `/sdd-compile`
→ `/sdd-lifecycle`.

Two of those steps are a human reading something rather than a tool producing something, and
they are the two with the highest leverage. `/sdd-clarify` is a command, but its job is to make
*you* decide about the gaps it found; the plan review has no command at all, because nobody can
outsource agreeing with a plan.

And not every change deserves the loop. A typo, a config value, a one-line fix with an obvious
test: say you are taking the fast path and take it. `AGENTS.md` says *work spec-first for
anything that changes behaviour* — deliberately not *always*.

## Next

- [Hands-On Walkthrough](Hands-On-Walkthrough) — run one complete cycle on a toy project
- [Commands](Commands) — what each command actually does
- Or just run `/sdd-overview` and let the assistant orient you
