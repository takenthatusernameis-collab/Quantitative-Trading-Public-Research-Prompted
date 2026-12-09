# Agentic Work Session Handoff

**Timestamp**: 2026-12-09T22:22:33Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Current State

- **Research Phase**: Complete (E001–E043)
- **Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts**: Located in `experiments/*.json` (canonical baseline)
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- **Seed**: `SEED=42` for reproducibility

## Key Commands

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

# Individual experiments
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py --universe large_liquid
SEED=42 python3 experiments/run_e025.py    # cointegration stat-arb (REJECTED)
SEED=42 python3 experiments/run_e041.py    # market-neutral portfolio (REJECTED)
SEED=42 python3 experiments/run_e042.py --n-sim 50  # min-var confirmatory (PARTIAL)
```

## Critical Conventions

1. **Never leave verification half-finished** - it overwrites `experiments/*.json` and restores them after
2. **Baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement
3. **Recovery**: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
4. **Cache coverage**: Enforced invariant - all data inputs must be pinned (ledger E048)
5. **Dependencies**: `pip install -r requirements.txt` (cvxpy/cvxopt optional)

## Important Notes

- The verification suite uses `.verify_snapshot/` (gitignored) with `ACTIVE.json` marker for crash recovery
- `ledger/golden_baseline.json` pins SHA-256 of all `experiments/*.json` artifacts
- `ledger/data_baseline.json` pins SHA-256 of all cached data files
- Optimizer determinism fixed via exact KKT active-set enumeration (ledger E050, commit 72dc947)
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- E030 16-ETF panel now committed (was previously live yfinance downloads)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Review any open issues in the ledger (E045, E048, E049, E050 entries)
4. Consider running `verify-quick` if baseline verification needed

(End of file - total 68 lines)
