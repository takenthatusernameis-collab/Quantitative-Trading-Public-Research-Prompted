# Agent Handoff - 2026-12-02T14:59:34Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043), surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands
```bash
# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py
# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
# Restore goldens after interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Critical Notes
- **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after
- Golden baseline pinned in `ledger/golden_baseline.json` (SHA-256 fingerprints)
- Data cache coverage enforced via `scripts/check_data_coverage.py` + `ledger/data_baseline.json`
- Optimizer determinism fixed by E050 (exact KKT active-set enumeration)
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- E030 16-ETF panel committed for reproducibility

## Next Steps (if any)
- Run `make check` to verify convention robustness + template validation
- Run `make verify-quick` for full 8-driver re-execution
- Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies