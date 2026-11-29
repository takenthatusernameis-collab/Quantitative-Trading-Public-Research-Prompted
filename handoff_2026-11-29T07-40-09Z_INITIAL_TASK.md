# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T07:40:09Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `fc24b198a63ffaedf2d75a32753ca4314c846ee0` (== `origin/main`, `0 0`)

## TL;DR — the one real task

Confirm the golden baseline is clean and run the convention-robustness check.

## Initial Task

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision deps: `python3 -m pip install -r requirements.txt`.
3. `SEED=42 python3 scripts/check_golden_baseline.py` — expect ALL 107 MATCH.
4. `SEED=42 python3 scripts/check_data_coverage.py` — expect PASS.
5. `SEED=42 bash scripts/check.sh` — expect PASS.

## Key Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`.
- Commit only on explicit user request.

*Created at user request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*