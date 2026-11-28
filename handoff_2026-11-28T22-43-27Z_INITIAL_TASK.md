# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T22:43:27Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `b61d474a046e9d252faba46e253d0cf25b6f817c`

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure float drift, no structural/string/gate changes).
Recover the 5 files from commit `c5038332`; do NOT re-pin.

## Verified state (2026-11-28T22:43:27Z)

- HEAD `b61d474a` == `origin/main`; branch `main`.
- Golden baseline BROKEN: `SEED=42 python3 scripts/check_golden_baseline.py` → FAIL (5 files):
  `experiments/cointegration_large_liquid.json`, `experiments/dollar_neutral_lowbeta_large_liquid.json`,
  `experiments/e037_portfolio.json`, `experiments/e042_lead_config_confirmatory.json`,
  `experiments/pairs_large_liquid.json`.
- Recovery source: commit `c5038332` (ancestor of HEAD); its blobs hash to the pinned values.
- Data coverage: PASS (35 inputs).
- No interrupted run (`.verify_snapshot/` absent).
- Environment gap: numpy/pandas not importable here; run `pip install -r requirements.txt`.

## Initial Task (do in order, then stop)

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision env: `python3 -m pip install -r requirements.txt`.
3. Reproduce baseline failure: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5).
4. Recover canonical baseline (surgical):
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. Surface diff; commit only if user asks.
7. Confirm data coverage: `SEED=42 python3 scripts/check_data_coverage.py`.
8. Fast sanity: `SEED=42 bash scripts/check.sh`.

## Key Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Close-to-close is primary convention.
- Do not re-open closed items E049/E050 or E041/E042 QP drift.

*This handoff was created for the next agentic work session.*