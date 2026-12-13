# Agent Handoff — Pointer

The current initial task message for the next agentic work session is the
timestamped file:

**`handoff_2026-12-13T05-49-31Z_INITIAL_TASK.md`** (2026-12-13T05:49:31Z)

Canonical copy: `ledger/HANDOFF.md` (identical tracked copy). Root stable
symlinks `.handoff.md`, `CURRENT.md`, `current.md`, `HANDOFF`,
`handoff__INITIAL_TASK.md` have been repointed in place to the same file.
Ignore all other `handoff_*`/`HANDOFF_*`/`*_INITIAL_TASK*` files and mirror
symlinks in the root and `.handoff/` — they are stale clutter from the
E652–E802 handoff-refresh loop. Do not create more of them; do not manufacture
another refresh unless the user explicitly asks again.

Read that file (or `ledger/HANDOFF.md`) and `AGENTS.md` first; provision
dependencies (`pip install -r requirements.txt` in a venv — not importable in
system Python at handoff time), then re-run the three baseline guards and
`SEED=42 bash scripts/check.sh`, report the baseline, and stop unless the user
gives a substantive task.
