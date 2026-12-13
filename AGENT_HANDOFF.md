# Agent Handoff — Pointer

The current initial task message for the next agentic work session is the
timestamped file:

**`.handoff/handoff_2026-12-13T03-31-29Z_INITIAL_TASK.md`** (2026-12-13T03:31:29Z)

Canonical copies/pointers (updated 2026-12-13T03:31:29Z): `ledger/HANDOFF.md`
(tracked copy, updated in place), root `.handoff.md`, `CURRENT.md`, `CURRENT`,
`HANDOFF` (symlinks), and this `AGENT_HANDOFF.md`.
Ignore all other `handoff_*`/`HANDOFF_*`/`*_INITIAL_TASK*` files and mirror
symlinks in the root and `.handoff/` — they are stale clutter from the
E652–E802 handoff-refresh loop. Do not create more of them.

Read that file (or `ledger/HANDOFF.md`) and `AGENTS.md` first; start with
`python3 -m pip install -r requirements.txt` if needed, then re-run the three
baseline guards and `SEED=42 bash scripts/check.sh`, then
`SEED=42 python3 run_all_verification.py --extended`.
