# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T14:14:42Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `d8d5a486` (checkpoint commit; real research state unchanged vs `c5038332`)
**Working tree:** only ignored `src/__pycache__/` bytecode shows as modified.

## Initial Task

HEAD carries a contaminated golden baseline: 5 of 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure float drift, not structural). Recover the 5 files from commit `c5038332`; do NOT re-pin.

Drifted files:
- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

Steps (run in order, then stop):
1. Provision deps: `python3 -m pip install -r requirements.txt`
2. `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files
3. `git checkout c5038332 -- experiments/` (only those 5 differ)
4. `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH"
5. Surface diff; commit only if user asks
6. `SEED=42 python3 scripts/check_data_coverage.py` (35 inputs)
7. `SEED=42 bash scripts/check.sh`

Do NOT re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do NOT commit unless explicitly asked. Do not invent new experiments.

*This handoff was created for the next agentic work session at 2026-11-29T14:14:42Z.*