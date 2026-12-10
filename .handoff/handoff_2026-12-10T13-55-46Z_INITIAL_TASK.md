# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T13:55:46Z
**Requested:** 2026-12-10T13:55:46Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `ba059fa2` (working tree clean)

## TL;DR

Research phase (E001–E043) complete; baseline healthy at HEAD `ba059fa2`. Next session's only job: confirm reproducibility, then stop. Do not invent work.

## Initial Task (in order, then stop)

1. Confirm no active run: `.verify_snapshot/` absent.
2. Provision env: `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. Re-confirm guards: `check_golden_baseline.py` (107), `check_goldens_clean.py`, `check_data_coverage.py` (35).
4. Fast sanity: `SEED=42 bash scripts/check.sh` → PASS.
5. Confirm reproducibility: `SEED=42 python3 run_all_verification.py` (~8 min) or `--extended` (~21 min); expect 0 differences.
6. If clean, report done and stop. Do not invent experiments.
7. Propose (do not execute) handoff-file cleanup plan; no deletions unreviewed.
8. Only if user asks: new pre-registered experiment E044+; never re-pin without ledger entry.

## Constraints

- Never re-pin artifacts/goldens to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Close-to-close primary convention.
- Optimizer validates on constraints, not solver status (E049/E050 closed; do not re-open).
- CI workflow cannot be created by agents; use local `make check`/`make verify*`.

## Quick Start

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py
SEED=42 python3 run_all_verification.py --restore-only
```

*This handoff was created for the next agentic work session.*
