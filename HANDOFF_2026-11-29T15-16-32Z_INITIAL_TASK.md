# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T16:13:25Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
# Convention robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Key Notes for Next Session
- All experiments are pre-registered with falsification expectations
- Golden files in `experiments/*.json` are canonical artifacts
- Verification suite backs up goldens before re-running and restores after
- Never commit verification output; restore with `--restore-only` if interrupted
- Data cached in `data/` (gitignored except pinned vintages)
- SEED=42 required for reproducibility

## Current State
- Research phase complete (E001–E043)
- Ledger at `ledger/RESEARCH_LEDGER.md` documents surviving strategies
- Verification suite ready to run