# Agentic Work Session Handoff

**Timestamp**: 2026-12-13T19:30:52Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is a quantitative trading research repository covering 2014–2026 US equities, futures, and macro data. Research phase is complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Critical Notes

1. **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores afterward.
2. **Never leave verification half-finished**: Use `SEED=42 python3 run_all_verification.py --restore-only` to recover if interrupted.
3. **Data**: Cached parquet in `data/` (gitignored except pinned vintages). Cache coverage is enforced invariant.
4. **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Next Steps for New Session

- Run `SEED=42 bash scripts/check.sh` to verify environment
- Check `ledger/RESEARCH_LEDGER.md` for current strategy status
- Review any open issues or TODOs in the codebase