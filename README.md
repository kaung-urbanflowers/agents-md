# agents-md

Shared coding principles for AI coding agents (Claude Code, Cursor, Aider, etc.) working in this repo.

## Files

- [AGENTS.md](AGENTS.md) — the canonical set of coding principles agents must follow.
- [CLAUDE.md](CLAUDE.md) — re-exports `AGENTS.md` so Claude Code picks it up automatically.

## Principles

`AGENTS.md` codifies five non-negotiable principles for every change:

- **SRP** — one reason to change per unit.
- **OCP** — extend by adding code, not editing working paths.
- **DRY** — one source of truth, but only after the pattern is real.
- **KISS** — simplest solution that works.
- **YAGNI** — no speculative features or flags.

When they conflict, YAGNI and KISS win over premature DRY; SRP and OCP guide how to split once duplication is real.

## Usage

Drop `AGENTS.md` into the root of any repo where you want agents to share the same baseline. Tools that read a different filename (e.g. Claude Code's `CLAUDE.md`) can re-export it with a single line:

```
@AGENTS.md
```
