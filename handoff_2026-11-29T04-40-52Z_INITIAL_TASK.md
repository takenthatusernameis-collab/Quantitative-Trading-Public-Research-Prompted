# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T04:40:52Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `67d6f138` (== `origin/main`)

## TL;DR — the one real task

HEAD carries a contaminated golden baseline: 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift, no
structural/string/gate changes). Recover the 5 files from commit `c5038332`; do NOT re-pin.

The 5 drifted artifacts (pinned SHA-256 -> actual):
- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

## Initial Task

1. Confirm no active verification run (`.verify_snapshot/` absent — verified absent at handoff time).
2. Provision deps: `python3 -m pip install -r requirements.txt`.
3. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files above).
4. Recover: `git checkout c5038332 -- experiments/` (only those 5 files differ; `c5038332` is an ancestor of HEAD and its blobs match the pinned baseline).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
6. Surface diff; commit recovery only if user asks.
7. `SEED=42 python3 scripts/check_data_coverage.py` (PASS).
8. `SEED=42 bash scripts/check.sh`.

## Key Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Recovery source `c5038332` (ancestor of HEAD, blobs match pinned).
- Commit only on explicit user request.

*Created at user request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*