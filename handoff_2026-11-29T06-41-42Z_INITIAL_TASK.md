# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T06:46:51Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `5ebb26dad48380715257fc0957a2f899bc755e87`
**Working tree:** clean (no modified tracked files; `.verify_snapshot/` absent).

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**: exactly 5 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift; no structural/string/gate changes). Recover those 5 files surgically from commit `c5038332` (an ancestor of HEAD whose blobs hash to the pinned SHA-256 values). Do **not** re-pin. Do **not** commit unless explicitly asked.

## Initial Task (do in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision env — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`.
3. Reproduce — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files under Evidence).
4. Recover (surgical, 5 files only):
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Verify — `SEED=42 python3 scripts/check_golden_baseline.py` (PASS) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree differs from HEAD on exactly those 5 — expected).
6. Run `SEED=42 bash scripts/check.sh`; expect all pass. Then stop.

## Constraints

- Do not re-pin goldens to silence drift; re-pinning only via `check_golden_baseline.py --update` after a deliberate code change recorded in `ledger/RESEARCH_LEDGER.md`.
- Do not commit verification output or recovered goldens unless explicitly asked.
- Always `SEED=42`. Never leave a verification run half-finished; recover via `--restore-only` or `git checkout c5038332 -- experiments/<file>`.
- Do not add another handoff-refresh entry as a deliverable; this file exists only because the user asked.

## Evidence (verified at 2026-11-29T06:46:51Z, HEAD 5ebb26da)

Drifted (pinned → actual):
- experiments/cointegration_large_liquid.json — a411825… → 33a35b18…
- experiments/dollar_neutral_lowbeta_large_liquid.json — c657c3af… → d946bdd6…
- experiments/e037_portfolio.json — dcaeb797… → 4eedc526…
- experiments/e042_lead_config_confirmatory.json — fa06eeb8… → 71c04548…
- experiments/pairs_large_liquid.json — 5ab39998… → 07f258de…

`git merge-base --is-ancestor c5038332 HEAD` succeeds; blobs at `c5038332` hash to pinned values.

*Created at user request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*
