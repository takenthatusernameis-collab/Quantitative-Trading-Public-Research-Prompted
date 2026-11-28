# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T22:51:06Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `0a28299e5d8ec13a965db40d1cab3ea4c67137ca`

## Initial Task

HEAD carries a contaminated golden baseline: 5 of 107 pinned artifacts under `experiments/`
differ from `ledger/golden_baseline.json` (pure float drift, no structural/string/gate changes).
Recover the 5 files from commit `c5038332`; do NOT re-pin.

Files to restore:
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

Steps:
1. Confirm no active verification run (`.verify_snapshot/` absent).
2. `python3 -m pip install -r requirements.txt` (numpy/pandas missing here).
3. `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. `git checkout c5038332 -- experiments/` (only those 5 differ).
5. `SEED=42 python3 scripts/check_golden_baseline.py` (expect ALL 107 MATCH).
6. Surface diff; commit only if user asks.
7. `SEED=42 python3 scripts/check_data_coverage.py` and `SEED=42 bash scripts/check.sh`.

Do not re-pin, run verification suite output into goldens, or commit without explicit approval.
See `handoff_2026-11-28T14-19-30Z_INITIAL_TASK.md` for full context.

*This handoff was created for the next agentic work session.*