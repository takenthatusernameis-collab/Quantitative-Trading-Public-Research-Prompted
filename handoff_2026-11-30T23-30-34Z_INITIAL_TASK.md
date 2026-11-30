# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T23:30:34Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

**Research Phase**: Complete (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Key Commands for Next Session

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Critical Notes

1. **Baseline Integrity**: `experiments/*.json` are canonical artifacts. Verification overwrites and restores them. Never leave a verification run half-finished.

2. **Recovery**: If interrupted, use `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

3. **Golden Baseline**: Compare with `ledger/golden_baseline.json` SHA-256 fingerprints before committing any changes to `experiments/`

4. **Data Coverage**: All data inputs must be pinned in `ledger/data_baseline.json` (enforced by `scripts/check_data_coverage.py`)

5. **Reproducibility**: Always use `SEED=42`. Close-to-close is v1.2.3 primary convention.

## Current State

- No active verification run detected
- All golden artifacts should be at HEAD
- Ready for next verification or experiment work

## Next Steps (Suggested)

1. Run `SEED=42 bash scripts/check.sh` to verify clean state
2. Run `SEED=42 python3 run_all_verification.py` for quick verification
3. Check `ledger/RESEARCH_LEDGER.md` for surviving strategies
4. Consider new experiment design if research phase continues
