# Handoff - 2026-12-02T12:49:01Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043), surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands (from AGENTS.md)
```bash
# Fast check (offline, seconds)
SEED=42 bash scripts/check.sh
# or
make check

# Quick verification (~8 min, 8 drivers)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min, 26 drivers + structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Critical Notes
- **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Golden baseline integrity**: `scripts/check_golden_baseline.py` compares artifacts to SHA-256 in `ledger/golden_baseline.json`
- **Cache coverage enforced**: `scripts/check_data_coverage.py` validates all data downloads are pinned
- **Seed**: Always `SEED=42` for reproducibility
- **Convention**: Close-to-close primary (v1.2.3), overnight decomposition reported alongside

## Recent Ledger Entries
- E049: Optimizer determinism fix (SLSQP status-gating removed)
- E050: Exact KKT active-set enumeration for tangency solver → bit-reproducible artifacts
- E048: E030 data panel pinned (16 ETFs), E029 fundamentals pinned offline-reproducible
- E045: E029 fundamentals snapshot committed in `data/fundamentals/`

## Verification Status (2026-11-23T05:17Z measurement)
- All 18 extended drivers: **0 differences** (numeric_tol=1e-4)
- E041: 354 → 133 → 0 numeric differences (fixed by E050)
- E042: Bit-reproducible under exact solver path

## Next Steps Available
- Run verification suite (quick/extended/full)
- Check golden baseline integrity
- Validate data coverage
- Review ledger for promotion candidates