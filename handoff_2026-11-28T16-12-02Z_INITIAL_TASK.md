# Agentic Work Session Handoff

**Timestamp**: 2026-11-28T16:12:02Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Current State
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- All experiments pre-registered with falsification expectations and promotion gates

## Quick Commands
```bash
# Fast convention-robustness check (~seconds)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Key Artifacts
- Canonical baselines: `experiments/*.json` (committed)
- Golden baseline pins: `ledger/golden_baseline.json`
- Data baseline pins: `ledger/data_baseline.json`
- Pinned data vintages: `data/vintages.json`, `data/fundamentals_vintages.json`

## Important Notes
- Verification suite overwrites `experiments/*.json` during run and restores after — never leave a run half-finished
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Never re-pin goldens to silence tolerance violations; only re-pin for deliberate code changes recorded in ledger
- `SEED=42` required for reproducibility (walk-forward + placebo RNG)
- Cache coverage enforced: `scripts/check_data_coverage.py` validates all download call sites

(End of file)
