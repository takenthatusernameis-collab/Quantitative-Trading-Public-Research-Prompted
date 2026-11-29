# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T06:44:59Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `76e30964d71d93341fee17c3f763968fde4ed4ab`
**Working tree:** clean under `experiments/`, `data/`, `ledger/`. `.verify_snapshot/` absent — no live or interrupted verification run.

## Initial Task (do these in order, then stop)

HEAD carries a contaminated golden baseline: exactly 5 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift; no structural/string/gate changes). Recover those 5 files from commit `c5038332` (verified ancestor of HEAD; all 5 blobs hash to pinned SHA-256). Do not re-pin. Do not commit unless explicitly asked.

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision environment — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`.
3. Reproduce the failure — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files).
4. Recover the canonical baseline (surgical, 5 files only):
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Verify recovery — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree differs from HEAD on exactly those 5 recovered files — expected; HEAD is the contaminated commit).
6. Run `SEED=42 bash scripts/check.sh`; expect all pass. Then stop.

## Constraints

- Do not re-pin `experiments/` artifacts to silence drift.
- Do not commit verification output or recovered goldens unless explicitly asked.
- `experiments/*.json` are canonical research artifacts; never leave a verification run half-finished.
- If interrupted mid-recovery: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout c5038332 -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.

## Evidence (verified at 2026-11-29T06:38:17Z, HEAD 76e30964)

Drifted goldens:
- experiments/cointegration_large_liquid.json (pinned a411825…, actual 33a35b18…)
- experiments/dollar_neutral_lowbeta_large_liquid.json (pinned c657c3af…, actual d946bdd6…)
- experiments/e037_portfolio.json (pinned dcaeb797…, actual 4eedc526…)
- experiments/e042_lead_config_confirmatory.json (pinned fa06eeb8…, actual 71c04548…)
- experiments/pairs_large_liquid.json (pinned 5ab39998…, actual 07f258de…)

*This handoff was created for the next agentic work session at 2026-11-29T06:44:59Z.*"
filePath: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/HANDOFF_2026-11-29T06-44-59Z_INITIAL_TASK.md