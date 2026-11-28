# Agentic Work Session Handoff

**Timestamp**: 2026-11-28T18:13:02Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Project Context

This is a quantitative strategy research repository covering 2014–2026 US equities, futures, and macro data. Research phase is complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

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

## Important Notes

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Do not commit verification output**: If a run is interrupted, restore before committing (`run_all_verification.py --restore-only`)
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`

## Baseline Integrity

See AGENTS.md for critical baseline integrity rules:
- `.verify_snapshot/` with `ACTIVE.json` marker for recovery
- `scripts/check_goldens_clean.py` compares working tree with HEAD
- `scripts/check_golden_baseline.py` compares with SHA-256 fingerprints in `ledger/golden_baseline.json`
- Never re-pin artifacts as side effect of verification — re-pinning requires ledger entry first

## Current State

No active verification run detected. Ready for next task.