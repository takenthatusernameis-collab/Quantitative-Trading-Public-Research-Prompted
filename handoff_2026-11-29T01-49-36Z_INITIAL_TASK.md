# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T01:49:36Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `1beeaf69e58c3392824c0b124143599abd83386c`
**Working tree:** clean except `src/__pycache__/cache_keys.cpython-312.pyc` (build artifact, ignore)

## TL;DR — the one real task

HEAD carries a contaminated golden baseline. 5 of the pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point
drift, no structural/string/gate changes). Recover the 5 files from commit
`c5038332`; do NOT re-pin and do NOT commit unless explicitly asked.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision environment — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`.
3. Reproduce baseline failure — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. Recover canonical baseline (surgical, 5 files):
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Verify recovery — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree differs from HEAD on the 5 recovered files).
6. Run `SEED=42 bash scripts/check.sh`; expect all pass.

## Constraints / gates (never move post-hoc)

- Do NOT re-pin `experiments/` artifacts to silence drift — re-pinning only happens via `check_golden_baseline.py --update` after a deliberate code change recorded in `ledger/RESEARCH_LEDGER.md`.
- Do NOT commit verification output or recovered goldens unless explicitly asked.
- `experiments/*.json` are canonical research artifacts; `run_all_verification.py` backs them up and restores them — never leave a verification run half-finished.
- If interrupted mid-recovery: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).

## Evidence

`SEED=42 python3 scripts/check_golden_baseline.py` FAILs on exactly:
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

*This handoff was created for the next agentic work session.*
