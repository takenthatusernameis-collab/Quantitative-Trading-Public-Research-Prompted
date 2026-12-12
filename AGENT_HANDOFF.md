# Agent Handoff — Pointer

The current initial task message for the next agentic work session is the
timestamped file:

**`.handoff/handoff_2026-12-12T10-49-37Z_INITIAL_TASK.md`** (2026-12-12T10:49:37Z)

Canonical pointers to it (repointed 2026-12-12T10:49:37Z): root `.handoff.md`,
`CURRENT.md`, `CURRENT`, `HANDOFF` (symlinks) and this `AGENT_HANDOFF.md`.
Ignore all other `handoff_*`/`HANDOFF_*`/`*_INITIAL_TASK*` files and mirror
symlinks in the root and `.handoff/` — they are stale clutter.

Read that file and `AGENTS.md` first; start with
`python3 -m pip install -r requirements.txt` if needed, then
`SEED=42 bash scripts/check.sh`.
