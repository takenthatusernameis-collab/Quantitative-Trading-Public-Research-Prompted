# Agent Handoff — 2026-11-29T04:36:09Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043); surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands
```bash
# Fast check (convention robustness + template validation)
SEED=42 bash scripts/check.sh
# Quick verification (~8 min, 8 drivers + batch + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# Extended verification (~21 min, 18 more drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
```

## Critical Integrity Notes
- **Never leave verification half-finished**: `experiments/*.json` are backed up to `.verify_snapshot/` with `ACTIVE.json` marker. Interrupted runs are recoverable via `run_all_verification.py --restore-only`.
- **Golden baseline protection**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement. Fix mismatches *before* committing.
- **Cache coverage invariant**: All `data.download()` call sites must have committed, SHA-256-pinned cache files (see `ledger/data_baseline.json`). Offline mode (`QUANT_RESEARCH_OFFLINE=1`) fails hard on missing cache.

## Recent State (2026-11-23 measurement)
- All 18 extended drivers reproduce with **0 differences** (numeric_tol=1e-4)
- E041/E042 tangency QP ill-conditioning resolved by E050 exact active-set enumeration (commit `72dc947`)
- E029 fundamentals pinned offline in `data/fundamentals/` per `data/fundamentals_vintages.json`
- E030 16-ETF panel committed and golden re-pinned

## Next Steps (if continuing)
1. Run `SEED=42 python3 run_all_verification.py --extended` to confirm current state
2. Review any new experiment ideas against pre-registration requirements
3. Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies

## Environment
- Python 3, deps: `numpy`, `pandas`, `scipy`, `pyarrow`, `statsmodels`, `yfinance`
- `cvxpy`/`cvxopt` optional (fallback to `scipy.optimize`)
- Seed always `SEED=42` for reproducibility