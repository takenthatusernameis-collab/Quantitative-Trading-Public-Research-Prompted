# Agentic Work Session Handoff

**Timestamp**: 2026-12-07T11:45:01Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase**: Complete (E001–E043)
- **Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts**: `experiments/*.json` (canonical baseline, pinned by `ledger/golden_baseline.json`)
- **Data Cache**: `data/` (gitignored except pinned 2026-10-11/2026-10-12 vintages)

## Quick Commands

```bash
# Fast convention-robustness check (~seconds)
SEED=42 bash scripts/check.sh
# or
make check

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Critical Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. Use `--restore-only` if interrupted.
2. **Golden baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement.
3. **Data coverage invariant**: All `data.download()` call sites must have committed, SHA-256-pinned cache files (enforced by `scripts/check_data_coverage.py`).
4. **Optimizer determinacy**: `src/portfolio_opt.py` validates on constraints, not solver exit status (ledger E049/E050).

## Next Session Suggestions

- Run `SEED=42 make check` to verify current state
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
- Consider extending sensitivity grids or new pre-registered experiments