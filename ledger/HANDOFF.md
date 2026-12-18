# Agentic Work Session Handoff

**Timestamp**: 2026-12-18T08:08:14Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands for Next Session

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

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Important Notes

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are canonical research artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Do not commit verification output**: If a run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` are first-class steps in `scripts/check.sh` — run them before committing

## Data & Reproducibility

- Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- 2026-10-12 vintage pinned in `data/vintages.json`
- 2026-10-11 vintage committed (E026/E028/E029/E030/E034/E036/E037 request this end date)
- E029 fundamentals separately pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- Cache coverage is enforced invariant: `scripts/check_data_coverage.py` validates all download call sites

## Dependencies

```bash
pip install -r requirements.txt  # numpy, pandas, scipy, pyarrow, statsmodels, yfinance
# cvxpy/cvxopt optional; falls back to scipy.optimize
```

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Run `SEED=42 python3 run_all_verification.py --skip-slow` for quick convention-only check
3. Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Check `.verify_snapshot/` for any stale snapshots if previous run was interrupted

---

*This handoff was created automatically at session start. Update as needed during work.*