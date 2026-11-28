# Agentic Work Session Handoff

**Timestamp**: 2026-11-28T19:15:13Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands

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

## Key Notes for Next Session

- **Baseline Integrity**: `experiments/*.json` are canonical research artifacts. The verification suite overwrites them while re-running and restores them afterwards. A verification run must never be left half-finished.
- **Recovery**: If interrupted, use `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Golden Baseline**: `ledger/golden_baseline.json` contains SHA-256 fingerprints of committed artifacts. Never re-pin as a side effect of running verification.
- **Seed**: Always use `SEED=42` for reproducibility.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals are separately pinned in `data/fundamentals/`.
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). cvxpy/cvxopt optional.

## Recent Verification Status

Per AGENTS.md (measured 2026-11-23T05:17Z):
- All 18 extended drivers reproduce with 0 differences (n_drivers=18, n_failed_drivers=0, numeric_tol=1e-4)
- E041/E042 ill-conditioned-QP drift closed by E050 fix (exact KKT active-set enumeration)
- E029 and E030 are offline-reproducible since 2026-10-20 with pinned data

## Next Steps Available

1. Run `make check` for fast convention-robustness check
2. Run `make verify-quick` for quick full verification (~8 min)
3. Run `make verify-extended` for extended verification (~21 min)
4. Run `make verify-full` for full verification (~15 min)
5. Run individual experiment drivers as needed

---

*This handoff was created automatically at session start. Update as needed during work.*