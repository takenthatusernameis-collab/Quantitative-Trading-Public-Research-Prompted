# Agent Handoff — 2026-11-30T06:28:06Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git Status**: Clean (no uncommitted changes expected)

## Initial Task for Next Session
**Run the fast convention check to confirm the environment is healthy before any deeper work:**

```bash
SEED=42 bash scripts/check.sh
```

If `check.sh` passes, proceed to verification. If it reports a golden mismatch, fix it before committing — a checkpoint commit that captures verification output silently replaces the canonical baseline.

## Key Commands for Next Session
```bash
# Fast convention check (offline, seconds)
SEED=42 bash scripts/check.sh

# Quick verification (~8 min; 8 drivers in the 5a block)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 committed drivers vs golden)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
```

## Critical Integrity Notes
- **Never leave verification half-finished**: `run_all_verification.py` backs up `experiments/*.json` to `.verify_snapshot/` and restores after. If killed (SIGKILL/OOM/timeout), recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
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
4. Consider promoting PARTIAL results (E042) with a dedicated pre-registered confirmatory run

(End of file)
" filePath">
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-11-30T06-28-06Z_INITIAL_TASK.md