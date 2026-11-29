# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T16:11:12Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

**Research Phase**: Complete (E001–E043)
**Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Quick Commands Reference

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

# Recover golden artifacts after interrupted verification
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Context

- **Seed**: Always use `SEED=42` for reproducibility
- **Golden files**: `experiments/*.json` are canonical artifacts - verification backs them up and restores after
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt`
- **Baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against corruption

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment health
2. Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies
3. Review any open items in the ledger (E042 PARTIAL, etc.)
4. Consider next research phase or production hardening

## Important Notes

- Never leave a verification run half-finished (golden files get overwritten)
- Use `--restore-only` if a run was interrupted
- CI workflow must be created manually via GitHub UI (template at `.github/workflow-templates/verification-gate.yml`)
- No separate linter configured - use `python3 -m py_compile` on changed files