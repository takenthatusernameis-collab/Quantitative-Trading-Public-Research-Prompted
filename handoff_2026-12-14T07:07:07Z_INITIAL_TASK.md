# Agentic Work Session Handoff

**Timestamp**: 2026-12-14T07:11:13Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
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

## Key Notes for Next Session
- Baseline integrity: `experiments/*.json` are canonical artifacts; verification overwrites and restores them
- Seed: Always use `SEED=42` for reproducibility
- Data: Cached parquet in `data/` (gitignored except pinned vintages)
- Dependencies: `pip install -r requirements.txt`
- No separate linter; use `python3 -m py_compile` on changed files

## Verification Status
- Last verification: Not run in this session
- Golden baseline: `ledger/golden_baseline.json` contains SHA-256 fingerprints
- Snapshot recovery: `.verify_snapshot/` with `ACTIVE.json` marker if interrupted

## Next Steps
1. Run `SEED=42 bash scripts/check.sh` for quick health check
2. Run `SEED=42 python3 run_all_verification.py` for full verification if needed
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy status