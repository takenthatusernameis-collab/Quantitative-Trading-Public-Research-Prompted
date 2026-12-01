# Agentic Work Session Handoff

**Timestamp:** 2026-12-01T04:28:23Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete.

**Key Resources:**
- `AGENTS.md` - Project commands, conventions, and verification procedures
- `ledger/RESEARCH_LEDGER.md` - Documented surviving validated strategies
- `experiments/*.json` - Canonical research artifacts (golden files)

## Verification Commands (from AGENTS.md)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
#   or
make verify
```

## Critical Integrity Notes

1. **Golden files** (`experiments/*.json`) are canonical artifacts. The verification suite backs them up before re-running and restores them afterward.
2. **Never commit verification output** - if a run is interrupted, restore with `run_all_verification.py --restore-only` or `git checkout -- experiments/`
3. **Baseline integrity**: `scripts/check_golden_baseline.py` compares artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`
4. **Cache coverage** is enforced - all data inputs must be pinned in `ledger/data_baseline.json`

## Next Steps for New Session

- Run `make check` to verify current state
- Check `ledger/RESEARCH_LEDGER.md` for current strategy status
- Review any open issues or TODOs in the codebase
- The project uses `SEED=42` for all reproducibility

## Environment

- Python 3 with numpy, pandas, scipy, pyarrow, statsmodels, yfinance
- cvxpy/cvxopt optional (falls back to scipy.optimize)
- Data cached in `data/` (gitignored except pinned vintages)