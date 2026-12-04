# Agentic Work Session Handoff

**Timestamp**: 2026-12-04T17:22:50Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

## Baseline Integrity Notes
- `experiments/*.json` are canonical research artifacts
- Verification suite overwrites them while re-running drivers and restores afterward
- Backup lives in repo-local `.verify_snapshot/` with `ACTIVE.json` marker
- Never leave a verification run half-finished
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only`

## Reproducibility
- **Seed**: Always use `SEED=42`
- **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Cache coverage**: Enforced invariant via `scripts/check_data_coverage.py`

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Review any open issues or planned experiments
4. Consider running verification suite to confirm baseline integrity

---
*This handoff was created automatically to provide durable context for the next agentic work session.*
