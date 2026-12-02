# Agentic Work Session Handoff

**Timestamp**: 2026-12-02T14:52:18Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

**Research Phase**: Complete (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Quick Commands Reference

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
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

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
# or
make verify

# Restore golden artifacts after interrupted verification
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Notes for Next Session

1. **Golden Files**: `experiments/*.json` are canonical research artifacts. Verification suite backs them up before re-running and restores afterward. Never leave a verification run half-finished.

2. **Reproducibility**: Always use `SEED=42`. Close-to-close is v1.2.3 primary convention.

3. **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages). E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`.

4. **Cache Coverage**: Enforced invariant. `scripts/check_data_coverage.py` validates all `data.download()` call sites.

5. **Optimizer Determinacy**: `src/portfolio_opt.py` validates solver answer on problem constraints, not solver exit status. E050 exact active-set enumeration makes E041/E042 bit-reproducible.

6. **No CI Workflow Creation**: Automated agents cannot create `.github/workflows/` — controller restores/cleans at checkpoints. Template at `.github/workflow-templates/verification-gate.yml`.

7. **Lint/Format**: Python 3 research repo. Check with `python3 -m py_compile` on changed files. No separate linter configured.

## Current Session Context

- Project initialized and ready for work
- All verification commands available
- Research ledger documents surviving strategies
- No active verification runs in progress

---

*This handoff was created automatically at session start. Update as needed during work.*