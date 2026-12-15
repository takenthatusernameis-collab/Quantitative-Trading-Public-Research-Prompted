# Agentic Work Session Handoff

**Timestamp**: 2026-12-15T22:12:54Z
**Workspace**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- Golden artifacts in `experiments/*.json` are canonical baselines

## Verification Commands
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

## Key Conventions
- **Seed**: Always use `SEED=42` for reproducibility
- **Convention**: Close-to-close primary (v1.2.3), overnight decomposition reported
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Cache coverage**: Enforced invariant — all `data.download()` calls must have pinned cache files
- **Golden files**: `experiments/*.json` are committed artifacts; verification backs up and restores them

## Critical Notes
- Never leave a verification run half-finished (goldens get overwritten during run)
- If interrupted: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Never re-pin golden artifacts to "silence" tolerance violations — only deliberate code changes recorded in ledger warrant re-pinning
- E041/E042 optimizer determinism fixed via E050 exact active-set enumeration (bit-reproducible)
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json` (offline-reproducible)
- E030 16-ETF panel committed (was unpinned, caused yfinance non-reproducibility)

## Next Session Suggestions
1. Run `SEED=42 bash scripts/check.sh` to verify baseline integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Review any open items in the ledger (E043+)