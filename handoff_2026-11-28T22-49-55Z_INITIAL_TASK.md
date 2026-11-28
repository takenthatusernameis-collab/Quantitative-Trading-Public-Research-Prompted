# Initial Task — Agentic Work Session Handoff

**Timestamp (UTC):** 2026-11-28T22:49:55Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `15d7f814147586b3fcfdbd8a6fd0f3dc77d819dd`

## TL;DR

No assigned task. Repository is idle and clean. The next session should await explicit user direction before
running any experiment, re-pin, recovery, or commit.

## Verified state

- HEAD `15d7f814147586b3fcfdbd8a6fd0f3dc77d819dd` on `main`; no tracked source changes under
  `experiments/`, `data/`, `ledger/`, or `src/` (only ignored `__pycache__/` artifacts differ).
- No interrupted verification run (`.verify_snapshot/` and `.verify_reports/` absent).
- `numpy`/`pandas` were not importable in the prior session — confirm `python3 -c "import numpy, pandas"`
  before running drivers; install with `python3 -m pip install -r requirements.txt` if missing.

## Task (in order, then stop)

1. Ask the user what to work on — **do not invent work**.
2. Only if asked to verify state: `SEED=42 bash scripts/check.sh` (fast), plus
   `check_golden_baseline.py` / `check_data_coverage.py` if needed.
3. Only if a run was interrupted: `SEED=42 python3 run_all_verification.py --restore-only`.
4. Never re-pin goldens, never commit verification output, never leave a run half-finished.
5. Commit only if explicitly asked by the user.

## Constraints (AGENTS.md)

- `experiments/*.json` are committed goldens; committed golden is authoritative, not latest re-run.
- Always `SEED=42`; close-to-close is v1.2.3 primary convention.
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.

*This handoff was created for the next agentic work session.*
