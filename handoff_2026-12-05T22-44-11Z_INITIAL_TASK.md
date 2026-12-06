# Agentic Work Session Handoff

**Timestamp**: 2026-12-06T03:40:21Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

**Research Phase**: Complete (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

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

## Key Integrity Notes

- **Golden files**: `experiments/*.json` are canonical artifacts - verification overwrites and restores them
- **Never leave verification half-finished** - use `--restore-only` to recover
- **Baseline integrity**: `scripts/check_golden_baseline.py` compares against SHA-256 in `ledger/golden_baseline.json`
- **Cache coverage**: Enforced invariant - all data inputs must be pinned per `ledger/data_baseline.json`
- **Seed**: Always use `SEED=42` for reproducibility

## Recent Critical Fixes (Ledger Entries)

- **E049**: Optimizer determinism - SLSQP status-gating removed, validates on constraints not exit status
- **E050**: Exact KKT active-set enumeration as primary tangency solver - made E041/E042 bit-reproducible
- **E045/E029**: E029 fundamentals snapshot pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- **E048**: E030 16-ETF input panel committed, golden re-pinned

## Next Session Guidance

1. Run `scripts/check.sh` first to verify baseline integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. If continuing verification: use appropriate `run_all_verification.py` flag
4. If modifying code: run `python3 -m py_compile` on changed files
5. Never commit verification output - restore goldens first with `--restore-only`

## Current Git State

Check with: `git status`, `git log --oneline -5`