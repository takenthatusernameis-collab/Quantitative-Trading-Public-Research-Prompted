# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T15:10:06Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative-Trading-Public-Research-Prompted

## Project Status
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- Verification suite operational: `make check`, `make verify`, `make verify-full`
- Last handoff created: `handoff_2026-11-29T14-15-08Z_INITIAL_TASK.md` (timestamp 2026-11-29T15:08:21Z)
- Git status: clean except untracked/modified `__pycache__` artifacts (no source changes pending)

## Key Commands
```bash
# Quick convention check (~seconds)
SEED=42 bash scripts/check.sh

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py

# Recover golden artifacts after an interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Important Notes
- Golden files in `experiments/*.json` are canonical artifacts
- Verification overwrites and restores them — never leave a run half-finished
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only`
- Cache coverage enforced via `scripts/check_data_coverage.py`
- Seed must always be `SEED=42` for reproducibility
- Replacing a golden requires re-pinning via `scripts/check_golden_baseline.py --update` and `scripts/check_data_coverage.py --update`

## Next Steps
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
- Run verification suite (`make check` / `make verify`) to confirm baseline integrity
- Check `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` for any drift
- Confirm no half-finished verification run owns `.verify_snapshot/` before starting new runs
