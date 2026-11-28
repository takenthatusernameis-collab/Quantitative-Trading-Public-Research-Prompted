# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T19:10:45Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `48a0041e2895d86c4b3c9316624f628fcc147b23`

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (verification-run capture, last-digit
float drift only). **Recover the 5 files from commit `c5038332`; do NOT re-pin.**

Files: `experiments/cointegration_large_liquid.json`, `experiments/dollar_neutral_lowbeta_large_liquid.json`,
`experiments/e037_portfolio.json`, `experiments/e042_lead_config_confirmatory.json`,
`experiments/pairs_large_liquid.json`.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision deps: `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on 5 files).
4. Recover: `git checkout c5038332 -- experiments/` (only 5 differ).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. Surface diff; commit only if user asks.
7. Confirm data coverage: `SEED=42 python3 scripts/check_data_coverage.py`.
8. Fast sanity: `SEED=42 bash scripts/check.sh`.

## Key Constraints

- `experiments/*.json` are committed goldens — never re-pin to silence drift, never commit
  verification output, never leave a run half-finished.
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention.
- Commit recovery only on explicit user approval.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
git checkout c5038332 -- experiments/
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 bash scripts/check.sh
```

*This handoff was created for the next agentic work session.*