# Contributing to jas

Thanks for your interest in contributing! jas is a small codebase with a
small team; this page tells you how to keep your change easy to merge.

## Getting started

```sh
git clone https://github.com/jasonli0226/jas-agent
cd jas-agent
go build ./cmd/jas
go test -race ./...
```

You need Go 1.27+. The binary is pure Go (`CGO_ENABLED=0`) with no external
runtime dependencies (no Node, Python, or system libraries) — `go build` should
just work.

## What to work on

- **Issues labelled `good first issue`** are the best starting point.
- Bugs and small fixes are always welcome. Before a large feature, open an
  issue first so we can agree on the approach.

## Ground rules

- **Keep the test suite green.** `go test -race ./...` must pass. CI runs on
  Linux, macOS and Windows; a change is only done when it passes on all three.
- **Docs follow features.** Every user-visible change (CLI flag, chat command,
  config key, exit code) updates `docs/manual.md` and, when the overview
  changes, `README.md`. The manual is embedded (`//go:embed`) and re-installed
  at every start, so its built-in skill copy ships with the binary: run
  `make manual` to refresh `cmd/jas/manual/jas/SKILL.md` in the same commit.
  A change to the `jas run` invocation surface (a flag or its meaning, an exit
  code, the event-log location) also updates
  `cmd/jas/manual/jas-run/SKILL.md` — the contract other agents load. Tests
  (`TestManual_*`, `TestManualSkill_*`, `TestJasRunSkill_*`) fail when any of
  these drifts from the binary, so run them.
- **Write the failing test first** for bug fixes and features, then the code
  that makes it pass.
- **Commit messages** follow `type: description` (`feat:`, `fix:`, `docs:`,
  `test:`, `refactor:`, `chore:`), one logical change per commit.
- **No secrets in code or tests** — read them from the environment.

## Sending a pull request

1. Fork the repo and create a branch (`fix/short-description` or
   `feat/short-description`).
2. Make your change with tests.
3. Run the full check locally:

   ```sh
   go vet ./...
   go test -race ./...
   ```

4. Open a pull request against `main`. Link the issue it closes, and say what
   changed and why. If the PR changes user-visible behavior, mention whether
   the docs were updated.

## Code layout

| Path | What it is |
|---|---|
| `cmd/jas/` | CLI entry points, subcommands, onboarding, embedded manual & built-in skills |
| `core/` | agent loop, events, execution policy, approval ladder, redaction, compaction, exit codes |
| `tools/` | built-in tools (`shell`, `read`, `write`, `edit`, `ls`, `grep`, opt-in `web_fetch`/`web_search`) |
| `providers/` | provider-neutral types, OpenAI Chat Completions and experimental Anthropic Messages adapters |
| `tui/` | inline terminal chat (Bubble Tea, no alt-screen) |
| `settings/` | layered config, profiles, named providers, `auth.json`, model catalog |
| `scenario/` | `.jas/scenario.yaml` parsing, validation, `project` tool, `jas bootstrap` scanner |
| `sandbox/` | opt-in shell sandboxing (bubblewrap, Landlock, Seatbelt) |
| `guard/` | prompt-injection classifier and review guard for untrusted web/shell content |
| `receipt/` | session log summarization, Markdown export, and event-chain verification |
| `jsonschema/` | stdlib JSON Schema validator behind `--output-schema` |
| `skills/` | Agent Skills discovery and catalog |
| `memory/`, `dream/` | per-profile/project memory store and `jas dream` consolidation |
| `sessions/`, `tasks/` | repo-local live session records and chat background tasks |
| `docs/` | user guides (`manual.md`, `providers.md`, `use-cases.md`), `event-log.md`, and `design/` |

## Questions

Open an issue for anything unclear — including which part of the codebase a
change belongs in. We would rather answer a question than review a PR built
on a wrong assumption.
