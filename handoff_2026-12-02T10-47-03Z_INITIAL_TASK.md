# Agentic Work Session Handoff

**Timestamp**: 2026-12-02T10:47:03Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands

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

## Key Notes

- **Seed**: Always use `SEED=42` for reproducibility
- **Golden files**: `experiments/*.json` are canonical artifacts - verification backs up and restores them
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Offline mode**: `QUANT_RESEARCH_OFFLINE=1` enforced during verification
- **Never commit verification output** - restore goldens first with `--restore-only`

## Current State

No active verification run. Working tree clean (assuming goldens match HEAD).

## Initial Task for Next Session

No specific task assigned. On starting, run `SEED=42 bash scripts/check.sh` to confirm environment integrity, review `ledger/RESEARCH_LEDGER.md` for strategy status, and proceed with any assigned experiment/verification work.

---
*Durable handoff created at session start for the next agentic work session.*
