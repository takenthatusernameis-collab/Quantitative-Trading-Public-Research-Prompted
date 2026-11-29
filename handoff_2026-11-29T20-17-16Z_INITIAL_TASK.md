# Agent Handoff — 2026-11-29T22:17:01Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands (from AGENTS.md)
```bash
# Fast convention check (~seconds)
SEED=42 bash scripts/check.sh
# or: make check

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py
# or: make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or: make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
# or: make verify-full

# Restore goldens after interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Critical Integrity Notes
- **Never leave verification half-finished**: `experiments/*.json` are backed up to `.verify_snapshot/` with `ACTIVE.json` marker. Run `--restore-only` if killed.
- **Golden baseline pinned in `ledger/golden_baseline.json`** — do not re-pin without ledger entry (E050 precedent).
- **Cache coverage enforced**: `scripts/check_data_coverage.py` validates all `data.download()` call sites against `ledger/data_baseline.json`.
- **Optimizer determinism**: `src/portfolio_opt.py` validates on constraints, not solver exit status (ledger E049). E050 exact active-set enumeration made artifacts bit-reproducible.

## Current State
- No active verification run (no `.verify_snapshot/ACTIVE.json`)
- All experiment drivers committed; `experiments/*.json` are canonical goldens
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Next Steps (if resuming work)
1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for surviving strategy dispositions
3. Decide on next experiment or verification target