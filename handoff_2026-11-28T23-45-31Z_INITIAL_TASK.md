# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T23:45:31Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `805f6f625ca1f8eefb8ea36fd4dd78950baa0d50` (== `origin/main`)

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift, no
structural/string/gate changes). Recovery source `c5038332` is an ancestor of HEAD; its
blobs match the pinned SHA-256 exactly. **Recover the 5 files from `c5038332`; do NOT re-pin.**

Files: `experiments/cointegration_large_liquid.json`, `experiments/dollar_neutral_lowbeta_large_liquid.json`,
`experiments/e037_portfolio.json`, `experiments/e042_lead_config_confirmatory.json`,
`experiments/pairs_large_liquid.json`.

## Initial Task (do in order, then stop)

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision deps: `python3 -m pip install -r requirements.txt` (numpy/pandas missing here).
3. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files.
4. Recover: `git checkout c5038332 -- experiments/` (only those 5 differ).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. Surface diff; commit only if explicitly asked.
7. Confirm data coverage: `SEED=42 python3 scripts/check_data_coverage.py`.
8. Fast sanity: `SEED=42 bash scripts/check.sh`.

## Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Only commit on explicit user request.

*Created at the user's request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*
