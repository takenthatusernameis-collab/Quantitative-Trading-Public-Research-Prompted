# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T14:16:10Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `60f88097e455fac5f54a2cb59620e511e49d7781` (== `origin/main`)
**Working tree:** clean except ignored `src/__pycache__/cache_keys.cpython-312.pyc` bytecode.

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure float drift, no structural/string/gate changes) — a verification-run capture. **Recover the 5 files from commit `c5038332`; do NOT re-pin.**

Files: `experiments/cointegration_large_liquid.json`, `experiments/dollar_neutral_lowbeta_large_liquid.json`, `experiments/e037_portfolio.json`, `experiments/e042_lead_config_confirmatory.json`, `experiments/pairs_large_liquid.json`.

## Initial Task (do in order, then stop)

1. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files.
2. Recover: `git checkout c5038332 -- experiments/` (only those 5 differ).
3. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
4. Data coverage: `SEED=42 python3 scripts/check_data_coverage.py` → PASS (35 inputs).
5. Fast sanity: `SEED=42 bash scripts/check.sh`.
6. Surface diff; commit the 5 restored files only if the user explicitly asks.

## Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- `SEED=42` always. Close-to-close is v1.2.3 primary convention.
- Do not commit unless explicitly asked.

*Created at user's request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff").*
