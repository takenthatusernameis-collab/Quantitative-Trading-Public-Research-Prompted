# Handoff - Agentic Work Session

**Timestamp:** 2026-12-02T14:01:05Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
```bash
# Fast convention-robustness check + template validation
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py

# Restore golden artifacts after interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Artifacts
- **Golden files:** `experiments/*.json` (canonical research artifacts)
- **Ledger:** `ledger/RESEARCH_LEDGER.md` (validated strategies)
- **Data cache:** `data/` (gitignored parquet, pinned vintages in `data/vintages.json`)
- **Fundamentals:** `data/fundamentals/` (pinned per `data/fundamentals_vintages.json`)

## Verification Suite Notes
- `run_all_verification.py` backs up goldens to `.verify_snapshot/` before re-running, restores after
- Never leave a verification run half-finished (goldens get overwritten)
- If interrupted: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard baseline integrity

## Current State
No active tasks. Ready for next session.