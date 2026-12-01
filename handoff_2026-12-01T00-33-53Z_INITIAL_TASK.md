# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T01:31:46Z
**Session**: Initial handoff for next agentic work session
**Project**: Quantitative-Trading-Public-Research-Prompted

## Project State

- **Phase**: Research phase complete (E001–E043)
- **Validated strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Current directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands

```bash
# Fast convention-robustness check + template validation
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min)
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

## Reproducibility Requirements

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close is v1.2.3 primary convention
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt`

## Critical Notes

1. **Golden files**: `experiments/*.json` are canonical artifacts. Verification suite overwrites and restores them.
2. **Never leave verification half-finished**: Must run `--restore-only` if interrupted.
3. **Cache coverage invariant**: All data inputs must be pinned (see `ledger/data_baseline.json`).
4. **Optimizer determinicity**: SLSQP status-gating removed; exact KKT active-set enumeration is primary tangency solver (E050 fix).

## Next Steps for New Session

1. Run `make check` to verify baseline integrity
2. Run `make verify-quick` for quick validation
3. Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies
4. Review any open issues or planned experiments

## Git Status

```bash
git status
git log --oneline -5
```