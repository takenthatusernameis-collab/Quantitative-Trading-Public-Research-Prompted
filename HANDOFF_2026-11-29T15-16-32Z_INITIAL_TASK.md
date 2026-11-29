# Handoff — 2026-11-29T16:13:48Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands
```bash
# Fast convention-robustness check + template validation
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min, E042 n_sim=50 + 96-config sensitivity)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Baseline Integrity (Critical)
- `experiments/*.json` are canonical artifacts — verification overwrites & restores them
- **Never leave a verification run half-finished** — use `--restore-only` to recover
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against baseline drift
- Cache coverage is enforced: all data inputs must be pinned in `ledger/data_baseline.json`

## Recent State
- Research phase complete, 43 experiments total
- Ledger documents surviving strategies and rejections
- E050 fix (exact KKT active-set enumeration) made E041/E042 bit-reproducible
- E029/E030 now offline-reproducible with pinned data vintages

## Next Steps (if any)
- Run verification suite to confirm baseline integrity
- Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
- Review any open items in the ledger

---
*Generated automatically for session continuity*