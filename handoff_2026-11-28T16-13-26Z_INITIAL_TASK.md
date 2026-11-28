# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-28T16:13:26Z
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `d6a81e82820575c2209f4623a40b367e3ff52a8d`
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure float drift, no structural/string/gate change).
**Recover the 5 files from commit `c5038332`; do NOT re-pin.**

Files:
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

Recovery:
```bash
git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json
```

Then verify: `SEED=42 python3 scripts/check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".

## Key Constraints
- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always SEED=42. Deps missing: run `python3 -m pip install -r requirements.txt` first.
- Commit recovery only on explicit user approval.

*This handoff was created for the next agentic work session.*