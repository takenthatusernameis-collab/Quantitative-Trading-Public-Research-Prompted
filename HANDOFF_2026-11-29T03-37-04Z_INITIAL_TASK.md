# Agentic Work Session Handoff

**Timestamp:** 2026-11-29T03:40:03Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Workspace:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands

```bash
# Fast convention-robustness check + template validation
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Key Context

- **Reproducibility seed:** Always use `SEED=42`
- **Golden files:** `experiments/*.json` are canonical artifacts - verification backs up and restores them
- **Data:** Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies:** `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)
- **Optimizer:** Uses scipy.optimize (cvxpy/cvxopt optional)

## Important Notes

- Verification runs must never be left half-finished - they overwrite golden files temporarily
- If interrupted: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Never commit verification output - restore goldens before committing
- Baseline integrity guarded by `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py`

## Next Steps / Open Items

[Add any specific tasks or context for the next session here]

---
*This handoff was created automatically at session start. Update with session-specific context as work progresses.*