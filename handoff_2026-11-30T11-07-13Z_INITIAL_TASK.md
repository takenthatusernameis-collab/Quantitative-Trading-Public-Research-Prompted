# Agent Handoff — 2026-11-30T11:07:13Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git Status**: Clean (no uncommitted changes expected)

## Key Commands for Next Session
```bash
# Fast convention check (offline, seconds)
SEED=42 bash scripts/check.sh

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min, n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Critical Integrity Notes
- **Never leave verification half-finished**: `run_all_verification.py` backs up `experiments/*.json` to `.verify_snapshot/` and restores after. If killed, recover with `--restore-only`.
- **Golden baseline protection**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement. Run `scripts/check.sh` before committing.
- **Offline reproducibility**: `QUANT_RESEARCH_OFFLINE=1` enforced in verification. Cache coverage validated by `scripts/check_data_coverage.py` against `ledger/data_baseline.json`.

## Current State
- Research phase complete (E001–E043)
- All experiments have pre-registered falsification expectations
- Verified strategies documented in `ledger/RESEARCH_LEDGER.md`
- No active verification run in progress (snapshot clean)

## Next Steps (if continuing)
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Choose verification tier based on time budget
3. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
4. Consider promoting PARTIAL results (E042) with dedicated confirmatory run

(End of file - total 42 lines)