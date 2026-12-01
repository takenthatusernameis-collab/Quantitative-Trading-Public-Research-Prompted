# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T17:16:09Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

- **Research Phase**: Complete (E001–E043)
- **Surviving Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Verification Suite**: Ready for reproduction/verification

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

- Always use `SEED=42` (walk-forward + placebo RNG)
- Data cached in `data/` (gitignored except pinned vintages)
- Golden files in `experiments/*.json` are canonical artifacts
- Verification suite backs up goldens before re-running and restores after

## Critical Notes

- Never leave a verification run half-finished (goldens get overwritten)
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Do not commit verification output - restore goldens before committing
- Cache coverage is enforced invariant (ledger E048)
- Optimizer determinicity fixed via E050 exact active-set enumeration (commit 72dc947)

## Next Session Suggestions

1. Run `make check` to verify baseline integrity
2. Run `make verify-quick` for fast verification
3. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
4. Check for any pending falsification expectations or promotion gates