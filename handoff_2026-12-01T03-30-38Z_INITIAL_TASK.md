# Agentic Work Session Handoff

**Timestamp:** 2026-12-01T13:12:29Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase:** Complete (E001–E043)
- **Surviving Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Verification Suite:** Available via `make verify-quick`, `make verify-extended`, `make verify-full`

## Key Commands for Next Session

```bash
# Fast convention-robustness check + template validation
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

## Critical Notes

1. **Golden files** in `experiments/*.json` are canonical artifacts - verification overwrites and restores them
2. **Never leave verification half-finished** - use `--restore-only` to recover if interrupted
3. **Data cache** in `data/` (gitignored except pinned vintages 2026-10-12, 2026-10-11)
4. **E029 fundamentals** pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
5. **Optimizer determinicity** validated by `tests/test_portfolio_opt.py` (part of `scripts/check.sh`)

## Next Steps (if continuing)

- Run verification suite to confirm reproducibility
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategy documentation
- Check `scripts/check_golden_baseline.py` for baseline integrity
- Consider CI workflow creation from `.github/workflow-templates/verification-gate.yml`