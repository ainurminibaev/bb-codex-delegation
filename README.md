**English** · [Русский](README.ru.md)

# Codex Delegation for BB

A [BB](https://getbb.app) plugin that makes work with Codex threads reliable,
from the brief to accepting the result. For anyone who hands tasks to Codex in
BB — people and agents that spawn Codex subthreads — and for people who drive
Codex directly.

- **Supervision** of delegated Codex threads: the child has a Goal, work is
  moving, and the parent hears about questions, errors, stalls and blocked goals.
- **Brief check**: once per child, a long brief (300+ characters) without a
  `/goal` line, context, assumptions/boundaries or acceptance criteria gets one
  message to the parent with a template of the missing parts.
- **Executor rules** added to every Codex thread in BB: plan and assumptions
  before code, follow the project's own way, ask before deviating, no stubs or
  disabled tests, run the checks and show the output, structured report.
- **Skill `codex-delegation`**: the mandatory delegation procedure for agents —
  when not to delegate, a 6-part brief, plan first, how to accept the result.

The plugin is self-contained. If the "Subscriptions Cascade" plugin is
installed, its threads on a Codex step count as Codex threads; without it the
plugin works the same.

## Install

```sh
bb plugin install 'git:https://github.com/ainurminibaev/bb-codex-delegation.git@^0.4.0'
bb codex-watch status
```

Requires BB 0.49 or newer (Plugin SDK 0.6.132+). Nothing to configure: all
features are on by default. Update with `bb plugin update codex-delegation-watch`
(BB follows compatible `vX.Y.Z` tags); remove with
`bb plugin remove codex-delegation-watch` (threads are not changed).

## Executor rules for Codex outside BB

The same rules ([codex/AGENTS.codex-worker.md](codex/AGENTS.codex-worker.md))
can go into Codex's global instructions on a machine — `$CODEX_HOME/AGENTS.md`,
by default `~/.codex/AGENTS.md` — so they apply when you drive Codex yourself,
with or without BB. Needs Node.js 18+:

```sh
node codex/install-rules.mjs --check    # 0: block up to date, 1: missing or outdated
node codex/install-rules.mjs --apply    # add or update the block
node codex/install-rules.mjs --remove   # take the block out (rollback)
```

The block sits between `<!-- BEGIN codex-delegation-watch … -->` and
`<!-- END … -->` markers. The rest of the file is never changed, repeating is
safe, and damaged markers stop the script without writing. `--file <path>`
targets another instructions file.

## Settings and commands

Settings → Installed plugins → Codex Delegation Watch, or
`bb codex-watch config get|set <key> <value>`: `enabled`, `autoEnroll`,
`defaultMode` (`supervise`/`observe`), `intervalMinutes` (1–60, 5),
`maxNudges` (0–10, 3), `checkGoal`, `checkBrief`.

```
bb codex-watch status [--all] [--json]
bb codex-watch check <thread> [--json]     # dry run
bb codex-watch add <thread> [--observe]
bb codex-watch mode <thread> supervise|observe
bb codex-watch remove <thread>
bb codex-watch resume-goal <thread>
```

Messages, the skill and the rules are in Russian. Details:
[README.ru.md](README.ru.md); why the procedure looks like this, with sources:
[docs/research.md](docs/research.md).

## Development

```sh
npm ci --include=dev
npm run typecheck
npm test
bb plugin build .
```

## License

MIT
