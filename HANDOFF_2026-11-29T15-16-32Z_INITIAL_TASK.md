# Agent Handoff — 2026-11-29T16:15:34Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git Status**: Clean (no uncommitted changes expected)

## Key Commands for Next Session
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min, E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py

# Individual experiment drivers
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py --universe large_liquid
SEED=42 python3 experiments/run_e025.py    # cointegration stat-arb (REJECTED)
SEED=42 python3 experiments/run_e041.py    # market-neutral portfolio (REJECTED)
SEED=42 python3 experiments/run_e042.py --n-sim 50  # min-var confirmatory (PARTIAL)
```

## Critical Invariants (Must Preserve)
1. **Golden artifacts**: `experiments/*.json` are canonical baselines — verification overwrites then restores them
2. **Seed**: Always `SEED=42` for reproducibility
3. **Data cache**: Parquet in `data/` (gitignored except pinned vintages 2026-10-12 / 2026-10-11)
4. **E029 fundamentals**: Pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
5. **Cache coverage**: Enforced by `scripts/check_data_coverage.py` — every download() call site must have a committed, SHA-256-pinned cache file
6. **Optimizer determinism**: `src/portfolio_opt.py` validates on constraints, not solver exit status (ledger E049)
7. **No commit of verification output**: Use `--restore-only` if interrupted

## Verification Suite Behavior
- Backs up goldens to `.verify_snapshot/` with `ACTIVE.json` pid marker
- Recovers at startup; refuses to start if another live run owns snapshot
- `--restore-only` recovers goldens after interrupted run
- `scripts/check_goldens_clean.py` fails on working-tree vs HEAD diff
- `scripts/check_golden_baseline.py` compares against SHA-256 in `ledger/golden_baseline.json`

## Recent Ledger Entries (Reference)
- **E045**: E029 offline-reproducible (fundamentals pinned)
- **E048**: E030 panel committed, golden re-pinned
- **E049**: Optimizer determinism fix (SLSQP status-gating removed)
- **E050**: Exact KKT active-set enumeration — E041/E042 now bit-reproducible (0 diffs)

## Next Steps (If Resuming Verification)
1. Run `SEED=42 python3 run_all_verification.py --restore-only` if previous run was interrupted
2. Run `SEED=42 bash scripts/check.sh` to verify baseline integrity
3. Run desired verification tier (`verify-quick`, `verify-extended`, `verify-full`)

## Environment
- Python 3, deps: `numpy`, `pandas`, `scipy`, `pyarrow`, `statsmodels`, `yfinance`
- Optional: `cvxpy`/`cvxopt` (fallback to `scipy.optimize`)
- No separate linter; use `python3 -m py_compile` on changed files