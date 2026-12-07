# Agentic Work Session Handoff

**Timestamp**: 2026-12-07T11:52:02Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research repository covering 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete.

**Surviving validated strategies** are documented in `ledger/RESEARCH_LEDGER.md`.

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

1. **Baseline Integrity**: `experiments/*.json` are canonical artifacts. Verification overwrites and restores them. Never leave a verification run half-finished.

2. **Recovery**: If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

3. **Golden Baseline**: `ledger/golden_baseline.json` pins SHA-256 of canonical artifacts. Re-pinning requires deliberate ledger entry.

4. **Data Cache**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/`.

5. **Reproducibility**: Always use `SEED=42`. Close-to-close is v1.2.3 primary convention.

## Next Steps for New Session

- Run `SEED=42 bash scripts/check.sh` to verify environment
- Check `ledger/RESEARCH_LEDGER.md` for current strategy status
- Review any open issues or planned extensions
- All experiments E001–E043 are complete; no active research tasks pending

---

*This handoff was created automatically at session start.*