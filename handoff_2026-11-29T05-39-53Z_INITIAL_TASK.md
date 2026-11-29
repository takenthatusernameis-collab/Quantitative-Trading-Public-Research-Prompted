# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T12:03:19Z
**Session ID**: Initial handoff created by Kilo agent
**Project**: Quantitative-Trading-Public-Research-Prompted

## Project State Summary

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Verification Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Critical Integrity Notes

1. **Golden artifacts**: `experiments/*.json` are canonical research artifacts. Verification suite overwrites them during re-run and restores afterward — **never leave a verification run half-finished**.

2. **Recovery**: If interrupted, use `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

3. **Baseline protection**: `scripts/check_golden_baseline.py` compares tracked artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`. Never re-pin as side effect of verification.

4. **Data cache**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages). Cache coverage is enforced invariant — `scripts/check_data_coverage.py` validates all download call sites.

5. **Optimizer determinacy**: `src/portfolio_opt.py` validates solver answer on problem constraints, never on solver exit status. E050 fix (exact KKT active-set enumeration) made E041/E042 bit-reproducible.

## Current Status

- Research phase: **COMPLETE** (E001–E043)
- Verified strategies: Documented in `ledger/RESEARCH_LEDGER.md`
- Golden baseline: Pinned in `ledger/golden_baseline.json`
- Data baseline: Pinned in `ledger/data_baseline.json`
- Fundamentals vintage: Pinned in `data/fundamentals_vintages.json` (E029 offline-reproducible)

## Next Session Guidance

- Run `make check` first to verify environment integrity
- Use `SEED=42` for all reproducibility
- Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
- All experiments are pre-registered with falsification expectations — goalposts never moved post-hoc