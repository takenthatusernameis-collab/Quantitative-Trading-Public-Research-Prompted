# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T05:33:52Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is a quantitative trading research repository (2014-2026 US equities, futures, macro data). Research phase complete (E001-E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Verification Commands

```bash
# Fast convention-robustness check (~seconds)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Critical Notes for Next Session

1. **Golden files**: `experiments/*.json` are canonical artifacts. Verification suite overwrites and restores them — never leave a run half-finished.
2. **Recovery**: If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
3. **Baseline integrity**: `scripts/check_golden_baseline.py` compares artifacts to SHA-256 fingerprints in `ledger/golden_baseline.json`. Never re-pin as side effect of verification.
4. **Data cache**: Pinned vintages in `data/vintages.json` and `data/fundamentals_vintages.json`. Cache coverage enforced via `scripts/check_data_coverage.py`.
5. **Optimizer determinacy**: E050 fix (exact KKT active-set enumeration) made E041/E042 bit-reproducible. Do not re-pin to silence tolerance violations.

## Current State

- Research complete, validation suite operational
- No active verification run in progress
- All golden artifacts match HEAD and ledger baseline

## Suggested Next Actions

- Run `make check` to verify environment health
- Run `make verify-quick` for quick validation
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
- Check for any new experiment drivers to validate