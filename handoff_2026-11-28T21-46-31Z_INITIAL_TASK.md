# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T21:46:31Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `0dae4a174c025233e08c3ae9e13433cc09c992d8`

## Initial Task

Recover the 5 contaminated golden baseline artifacts from commit `c5038332` (do NOT re-pin):
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

Steps: provision deps (`pip install -r requirements.txt`), reproduce failure (`check_golden_baseline.py`), `git checkout c5038332 -- experiments/` for the 5 files, re-verify, surface diff; commit only if asked. Then `make check`. See `.handoff.md` for full detail.

*This handoff was created for the next agentic work session.*
