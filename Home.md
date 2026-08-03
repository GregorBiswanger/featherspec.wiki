# FeatherSpec Wiki

**Spec-driven development that works in Claude Code _and_ GitHub Copilot — from the same files.**

The [README](https://github.com/GregorBiswanger/featherspec) gets you running in two minutes.
This wiki holds everything else: the reference material, the reasoning behind the design, and
the details you only need once you are actually using it.

## Start here

| Page | What's in it |
| --- | --- |
| [Getting Started](Getting-Started) | Install, open in either tool, verify what actually loaded |
| [Hands-On Walkthrough](Hands-On-Walkthrough) | A full SDD cycle in ~45 minutes, PO and Dev in pairs |
| [Commands](Commands) | Every `/sdd-*` command in detail |

## Reference

| Page | What's in it |
| --- | --- |
| [Specs and Plans](Specs-and-Plans) | Document structure, lifecycle, acceptance criteria, traceability |
| [Memory Bank](Memory-Bank) | The four files and what belongs in each |
| [Repository Layout](Repository-Layout) | Every file and folder, and why it exists |
| [Configuration](Configuration) | Shared vs. local settings, auto memory, MCP, hooks |
| [Extending FeatherSpec](Extending-FeatherSpec) | Add your own commands and rules |

## Design and interop

| Page | What's in it |
| --- | --- |
| [Interop Matrix](Interop-Matrix) | Exactly what VS Code Copilot reads from `.claude/`, with sources |
| [Design Decisions](Design-Decisions) | Why commands and not skills, why one source of truth, the documented exceptions |
| [Committing to One Tool](Committing-to-One-Tool) | Strip out the other tool later, mechanically |
| [Migrating from copilot-spec-driven-template](Migrating-from-copilot-spec-driven-template) | What changed from the predecessor |

## Help

| Page | What's in it |
| --- | --- |
| [Troubleshooting](Troubleshooting) | Commands not showing up, rules not applying, diagnostics |
| [FAQ](FAQ) | Short answers to the recurring questions |

## What FeatherSpec is — and is not

- **Is:** a repository scaffold that makes an AI coding assistant work spec-first — write a
  spec, plan against it, implement, validate, and keep a small version-controlled Memory Bank in
  sync. The same `/sdd-*` commands exist in both tools because each workflow is written down
  *once*, so it reads identically in docs, videos, and talks.
- **Is not:** a program. There is nothing to install or run. If a feature cannot be expressed in
  Markdown plus native tool configuration, it does not belong here.
