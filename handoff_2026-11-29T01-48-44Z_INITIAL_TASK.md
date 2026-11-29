# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T01:48:44Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `6ef89683162e103fc85af7e962c072b110d3b718`

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift,
no structural/string/gate changes). Recover the 5 files from commit `c5038332`; do NOT re-pin.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision environment — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. Reproduce baseline failure — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. Recover canonical baseline (surgical, 5 files): `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Verify recovery — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree differs from HEAD on the 5 files).
6. Run `SEED=42 bash scripts/check.sh`; expect all pass.

Do NOT re-pin, overwrite goldens, or commit unless explicitly asked.
" filePath="/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-11-29T01-48-44Z_INITIAL_TASK.md"