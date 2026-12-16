# Agentic Work Session Handoff

**Timestamp**: 2026-12-16T09:55:45Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Key Integrity Notes

- **Golden files**: `experiments/*.json` are canonical artifacts. Verification suite backs them up before re-running and restores afterward.
- **Recovery**: If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Baseline**: Compare tracked artifacts with SHA-256 in `ledger/golden_baseline.json` using `scripts/check_golden_baseline.py`
- **Data cache**: Pinned vintages in `data/vintages.json` and `data/fundamentals_vintages.json`. Cache coverage enforced via `scripts/check_data_coverage.py`
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). `cvxpy`/`cvxopt` optional.

## Current State

No active verification run detected. Repository is at a clean baseline ready for next task. Git status clean; last commit `f1e75efa chore(kilo): checkpoint agent session`.

## Next Session Guidance

1. Run `make check` to verify convention robustness before any changes
2. Use `SEED=42` for all reproducible runs
3. Never commit verification output — restore goldens first if interrupted
4. Pre-register any new experiments with falsification expectations and sensitivity grids
5. Record negative results honestly (REJECTED / PARTIAL) with evidence
6. Add any new data input to cache and re-pin via `scripts/check_data_coverage.py --update`

---

*Generated for durable handoff to next agentic session*
