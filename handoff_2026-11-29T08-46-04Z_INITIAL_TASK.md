# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T08:46:04Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `cca7d4c7` (`chore(kilo): checkpoint agent session`, working tree clean)

## TL;DR — the one real task

No open task carried from the previous session. The working tree is clean at `cca7d4c7`.
Next session: pick up whatever the user asks; default verification entry point is `SEED=42 bash scripts/check.sh`.

## Initial Task

1. Read this file (`handoff_2026-11-29T08-46-04Z_INITIAL_TASK.md`) and any user request.
2. Confirm no active verification run (`.verify_snapshot/` must be absent).
3. Provision deps if needed: `python3 -m pip install -r requirements.txt`.
4. Run the convention/robustness check: `SEED=42 bash scripts/check.sh` (or `make check`).
5. If a specific experiment was requested, run its driver, e.g. `SEED=42 python3 experiments/run_e025.py`.
6. Commit only on explicit user request; never commit verification output.
7. Before ending, write the next handoff file (`handoff_<timestamp>Z_INITIAL_TASK.md`) and re-point `handoff_CURRENT` / `handoff_LATEST` at it.

## Key Constraints

- Always `SEED=42`. Never re-pin goldens to silence drift; never leave a verification run half-finished.
- `experiments/*.json` are canonical artifacts; verification restores them after re-running — do not commit driver output.
- Recover interrupted runs with `SEED=42 python3 run_all_verification.py --restore-only`.

*Created at user request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*
