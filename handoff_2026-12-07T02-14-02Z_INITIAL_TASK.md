# Agentic Work Session Handoff

**Timestamp**: 2026-12-07T11:46:41Z
**Session ID**: Initial handoff created by Kilo agent
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

- **Research Phase**: Complete (E001–E043)
- **Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Current State**: Ready for verification/reproduction tasks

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

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Important Notes

1. **Baseline Integrity**: `experiments/*.json` are canonical artifacts. Verification suite overwrites and restores them. Never leave a verification run half-finished.

2. **Reproducibility**: Always use `SEED=42`. Close-to-close is v1.2.3 primary convention.

3. **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/`.

4. **Golden Files**: Committed artifacts in `experiments/`. Run `run_all_verification.py --restore-only` if interrupted.

5. **CI Gate**: Template at `.github/workflow-templates/verification-gate.yml` - maintainer must create via GitHub UI.

## Next Steps for New Session

- Run `SEED=42 bash scripts/check.sh` to verify environment
- Check `ledger/RESEARCH_LEDGER.md` for current strategy status
- Use `make verify-quick` for standard verification workflow