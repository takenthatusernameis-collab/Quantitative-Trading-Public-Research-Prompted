# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T08:49:59Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `8b95b29c45f702638070f34f14b1da4dca0f81b7` (== `origin/main`, `0 0`, working tree clean)
**Active verification run:** none (`.verify_snapshot/` absent)

## TL;DR — the one real task

HEAD carries a contaminated golden baseline: **5 of the 107** pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift —
no structural/string/gate changes). Recover the 5 files from commit `c5038332`
(verified ancestor of HEAD; its blobs match the pinned SHA-256 exactly). Do **NOT**
re-pin to silence the drift.

The 5 drifted artifacts (pinned → actual):
- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

## Initial Task

1. Read this file and any user request.
2. Confirm no active verification run: `.verify_snapshot/` must be absent.
3. Provision deps if needed: `python3 -m pip install -r requirements.txt`.
4. Reproduce the failure (read-only): `SEED=42 python3 scripts/check_golden_baseline.py`
   → expect FAIL on the 5 files above.
5. Recover the pinned artifacts (only these 5 differ):
   `git checkout c5038332 -- experiments/`
   (targeted alternative: `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`)
6. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
7. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS.
8. `SEED=42 bash scripts/check.sh` (convention + template validation).
9. Surface the diff to the user; **commit the recovery only if the user explicitly asks.**
10. Before ending, write the next `handoff_<timestamp>Z_INITIAL_TASK.md` and re-point
    `handoff_CURRENT` / `handoff_LATEST` / `handoff_NEXT` at it.

## Key Constraints

- Always `SEED=42`. Never re-pin goldens to silence drift; never commit verification output;
  never leave a verification run half-finished.
- `experiments/*.json` are the canonical artifacts; the suite restores them after re-running.
  Do not commit driver output. Recover interrupted runs with
  `SEED=42 python3 run_all_verification.py --restore-only`.
- Recovery source is `c5038332` (ancestor of HEAD, blobs match the pinned baseline). If `HEAD`
  already carries a captured run, restore the pinned blobs from that commit rather than
  `git checkout -- experiments/` (which would restore whatever HEAD holds).
- Commit only on explicit user request.

*Created at user request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*