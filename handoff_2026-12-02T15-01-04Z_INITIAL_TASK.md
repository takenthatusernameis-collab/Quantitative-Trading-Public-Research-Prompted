# Agentic Work Session Handoff

**Timestamp**: 2026-12-04T08:23:24Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is a quantitative trading research repository covering 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete. Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Verification Commands

```bash
# Fast convention-robustness check (~seconds, offline)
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

## Critical Notes

1. **Never leave verification half-finished** - it overwrites `experiments/*.json` and restores them after. Use `--restore-only` to recover if interrupted.
2. **Golden baseline integrity** - `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` protect against accidental baseline replacement.
3. **Data cache coverage is enforced** - `scripts/check_data_coverage.py` requires all data inputs to be pinned.
4. **SEED=42** must always be used for reproducibility.

## Next Steps for New Session

- Run `make check` to verify environment health
- Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
- Check `experiments/` for committed golden artifacts
- Run verification suite as needed for the task at hand