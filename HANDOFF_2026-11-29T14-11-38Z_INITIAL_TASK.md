# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T14:11:38Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `36eac5ef` (== `origin/main`)

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift, no structural/string/gate-flag changes). Recover the 5 files from commit `c5038332`; do NOT re-pin.

The 5 drifted files:
- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

## Initial Task (run in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision deps — `python3 -m pip install -r requirements.txt`.
3. Reproduce baseline failure — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. Recover canonical baseline — `git checkout c5038332 -- experiments/`.
5. Re-verify — `SEED=42 python3 scripts/check_golden_baseline.py` (expect ALL 107 match).
6. Surface diff; commit only if user asks.
7. Confirm data coverage — `SEED=42 python3 scripts/check_data_coverage.py`.
8. Fast sanity — `SEED=42 bash scripts/check.sh`.

Do not re-pin, run `check_golden_baseline.py --update`, overwrite goldens, or commit without explicit approval.

*This handoff was created for the next agentic work session at 2026-11-29T14:11:38Z.*