# Agentic Work Session Handoff

**Timestamp**: 2026-12-06T03:41:51Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Key Artifacts
- `experiments/*.json` - Canonical research artifacts (golden files)
- `ledger/RESEARCH_LEDGER.md` - Documented surviving validated strategies
- `ledger/golden_baseline.json` - SHA-256 fingerprints of golden artifacts
- `data/vintages.json` - Pinned data vintage (2026-10-12)
- `data/fundamentals_vintages.json` - Pinned fundamentals snapshot for E029

## Verification Suite Notes
- The suite backs up golden files to `.verify_snapshot/` before re-running and restores them afterward
- Never leave a verification run half-finished (use `--restore-only` to recover)
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` are first-class steps in `scripts/check.sh`

## Current State
No active tasks. Ready for next research or verification work.