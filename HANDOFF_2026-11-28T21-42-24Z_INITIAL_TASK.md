# Agentic Work Session Handoff

**Timestamp**: 2026-11-28T22:46:57Z
**Session**: Initial task message for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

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

## Key Files & Directories
- `experiments/` - Canonical research artifacts (JSON golden files)
- `src/` - Core scripts (batch_run.py, validate.py, portfolio_opt.py, etc.)
- `ledger/RESEARCH_LEDGER.md` - Documented surviving validated strategies
- `data/` - Cached parquet data (gitignored except pinned vintages)
- `scripts/` - Verification and utility scripts
- `tests/` - Test suite (including test_portfolio_opt.py)

## Verification Suite Notes
- `run_all_verification.py` backs up `experiments/*.json` before re-running and restores them afterward
- Never leave a verification run half-finished (use `--restore-only` to recover)
- `SEED=42` required for reproducibility
- Golden baseline integrity enforced via `ledger/golden_baseline.json` (SHA-256 pinned)

## Current State
No active work in progress. Ready for next task assignment.

---
*This handoff was created automatically at session initialization.*