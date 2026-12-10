# Agentic Work Session Handoff

**Timestamp**: 2026-12-10T11:52:36Z
**Session**: Initial handoff for next agentic work session

## Project Context

This is an independent reproducible quantitative-strategy research repository covering 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete. Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Critical Notes

1. **Never leave a verification run half-finished** - it overwrites `experiments/*.json` and restores them after. Use `--restore-only` to recover if interrupted.
2. **Golden files are canonical** - `experiments/*.json` are committed artifacts. Verification backs them up and restores them.
3. **Data cache coverage is enforced** - all `data.download()` call sites must have pinned cache files matching `ledger/data_baseline.json`.
4. **SEED=42** is mandatory for reproducibility (walk-forward + placebo RNG).
5. **Do not commit verification output** - restore goldens before committing.

## Current State

- Research phase complete (E001–E043)
- All experiment drivers in `experiments/` directory
- Golden artifacts in `experiments/*.json` (committed)
- Data vintages pinned in `data/vintages.json` and `data/fundamentals_vintages.json`
- Ledger at `ledger/RESEARCH_LEDGER.md` with all dispositions

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Run verification suite if needed: `SEED=42 python3 run_all_verification.py --skip-slow` for quick convention check
4. Review any open issues in the ledger before starting new experiments

---
*This handoff was created automatically at session start. Update as needed.*