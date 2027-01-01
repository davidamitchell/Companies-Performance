# ADR-0009: Agent Instructions in AGENTS.md

Date: 2026-12-11
Status: Accepted (supersedes the file location in ADR-0006)

## Context

ADR-0006 put agent instructions in `.github/copilot-instructions.md`, which only GitHub Copilot reads. The repository is also worked on by other agents, and the instructions needed a new section: data inputs that must be refreshed by hand (ADR-0008).

## Options considered

1. **Keep `.github/copilot-instructions.md`** — rejected: Copilot-specific.
2. **`AGENTS.md` at the repo root (chosen)** — the cross-agent convention read by Copilot, Codex, Claude Code and others.
3. **Both files** — rejected: two copies drift.

## Decision

Move the file with `git mv` to `AGENTS.md` (history preserved); remove the old path. Content from ADR-0006 stays. Added: submodule setup/update commands, working rules (feature branches, PR template), and a Manual Data Inputs section pointing to `data-refresh.md`. Older BACKLOG/PROGRESS/CHANGELOG entries that mention the old path are history and are left unchanged.

## Consequences

- Positive: one instruction file for every agent; the data-refresh procedure is discoverable.
- Negative: tooling that hard-codes the old path no longer finds it (none known in this repo).
