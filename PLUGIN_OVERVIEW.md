# Codex Delegation

Keeps delegated Codex work on track in BB: supervision of Codex child threads,
a one-time check of the brief, executor rules for every Codex thread, and the
`codex-delegation` skill with the delegation procedure.

## What you get

- Goal, progress and problem supervision with a limited number of nudges; the
  parent thread is told about questions, errors, stalls and blocked goals.
- One message to the parent when a long brief lacks a goal, context,
  assumptions/boundaries or acceptance criteria, with a template to add.
- Executor rules in every Codex thread: plan and assumptions first, the
  project's own approach, ask before deviating, no stubs or disabled tests,
  checks with output, a structured report.
- `codex/install-rules.mjs` to install the same rules into Codex's global
  `AGENTS.md` for Codex used outside BB.

## Requirements

BB 0.49 or newer. Works with or without the Subscriptions Cascade plugin.
