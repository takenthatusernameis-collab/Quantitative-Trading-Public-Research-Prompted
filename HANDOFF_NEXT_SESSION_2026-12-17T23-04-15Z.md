# Agentic Work Session Handoff

**Timestamp:** 2026-12-18T01:55:53Z
**Session ID:** Current session
**Project:** Quantitative-Trading-Public-Research-Prompted

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Verification Commands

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

- `experiments/*.json` are canonical research artifacts — verification suite overwrites and restores them
- **Never leave a verification run half-finished** — use `--restore-only` to recover if interrupted
- Golden baseline pinned in `ledger/golden_baseline.json` — do not re-pin without ledger entry
- Data cache coverage enforced via `scripts/check_data_coverage.py` and `ledger/data_baseline.json`

## Recent Context

- E050 fix (exact KKT active-set enumeration) landed commit `72dc947` — resolved E041/E042 optimizer drift
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json` (offline-reproducible)
- E030 16-ETF panel committed (resolved yfinance non-reproducibility)
- All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Review any open issues in the ledger (E043+ entries)

## Environment

- Python 3, dependencies in `requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)
- cvxpy/cvxopt optional; optimizer falls back to scipy.optimize
- Data cached in `data/` (gitignored except pinned vintages)