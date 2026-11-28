# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-28T16:08:37Z
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `be32e540838fa7af64e77c9bb0505709ac2bcb4e`
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## CLEAR INITIAL TASK

HEAD carries a contaminated golden baseline: 5 of 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure float drift, no structural/gate change). Recover the 5 files from commit `c5038332`; do NOT re-pin. Do not commit unless asked.

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision deps: `python3 -m pip install -r requirements.txt`.
3. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. Recover: `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` (expect ALL 107 MATCH).
6. Surface diff; commit only if asked.
7. Data coverage: `SEED=42 python3 scripts/check_data_coverage.py`.
8. Fast sanity: `SEED=42 bash scripts/check.sh`.

Do not re-pin, run `--update`, overwrite goldens, or create another handoff. Commit recovery only on explicit approval.

*Created at user request: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."*
