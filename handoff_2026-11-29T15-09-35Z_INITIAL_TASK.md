# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T15:09:35Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `318371c69a137d87c4c682acc9a5c0b91df69ca3` (== `origin/main`)

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (verification-run capture, float drift only).
**Recover the 5 files from commit `c5038332`; do NOT re-pin.**

## Verified state (2026-11-29T15:09:35Z)

- **HEAD** `318371c6` == `origin/main`; branch `main`.
- **Golden baseline: BROKEN at HEAD.** `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL (5 files)**:
  - `experiments/cointegration_large_liquid.json`
  - `experiments/dollar_neutral_lowbeta_large_liquid.json`
  - `experiments/e037_portfolio.json`
  - `experiments/e042_lead_config_confirmatory.json`
  - `experiments/pairs_large_liquid.json`
- **Recovery source verified**: `c5038332` is an ancestor of HEAD; blobs match pinned SHA-256.
- **Data coverage: PASS** (35 inputs).
- **No interrupted run**: `.verify_snapshot/` absent.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision env if needed: `python3 -m pip install -r requirements.txt`.
3. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. Recover: `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. Surface diff; commit only if user asks.
7. Confirm data coverage: `SEED=42 python3 scripts/check_data_coverage.py`.
8. Fast sanity: `SEED=42 bash scripts/check.sh`.

## Key Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Recovery commit: `c5038332`.

*This handoff was created for the next agentic work session.*
