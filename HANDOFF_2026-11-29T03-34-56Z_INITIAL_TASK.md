# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T03-34-56Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `0b7ef72e` (== `origin/main`)
**Working tree:** clean under `experiments/`, `data/`, `ledger/`.

## Initial Task

Recover 5 contaminated golden artifacts from commit `c5038332`:
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

Run `SEED=42 python3 scripts/check_golden_baseline.py` to reproduce, then
`git checkout c5038332 -- <5 files>`, verify PASS, run `SEED=42 bash scripts/check.sh`.

Do not re-pin. Do not commit unless explicitly asked.
