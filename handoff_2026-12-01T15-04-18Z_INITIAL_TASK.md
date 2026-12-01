# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T15:04:18Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Session**: Initial task message for next agentic work session

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Key Artifacts

- **Golden files**: `experiments/*.json` - canonical research artifacts (never modified by verification)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` - surviving validated strategies
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Verification**: `run_all_verification.py` backs up goldens before re-running and restores after

## Critical Rules

1. **Never leave verification half-finished** - it overwrites `experiments/*.json` and restores after
2. **Always use `SEED=42`** for reproducibility
3. **Do not commit verification output** - restore goldens first with `--restore-only`
4. **Cache coverage is enforced** - all data inputs must be pinned per `ledger/data_baseline.json`

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Determine if new experiments or verification runs are needed
4. Follow pre-registration discipline for any new experiments

---
*This handoff was created automatically at session start. Update as needed for subsequent sessions.*
