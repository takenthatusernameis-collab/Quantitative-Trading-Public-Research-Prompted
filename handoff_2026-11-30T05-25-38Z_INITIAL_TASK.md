# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T05:34:32Z
**Session ID**: Initial handoff created by Kilo
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research repository covering 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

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

## Critical Notes for Next Session

1. **Baseline Integrity**: `experiments/*.json` are canonical research artifacts. Verification suite overwrites them during runs and restores afterward. Never leave a verification run half-finished.

2. **Golden Files**: The committed goldens in `experiments/` are authoritative. If `scripts/check.sh` reports a golden mismatch, fix it before committing.

3. **Reproducibility**: Always use `SEED=42`. Cache coverage is enforced - `scripts/check_data_coverage.py` validates all data inputs.

4. **Verification Recovery**: If interrupted, use `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

5. **Key Files to Review**:
   - `ledger/RESEARCH_LEDGER.md` - surviving validated strategies
   - `ledger/golden_baseline.json` - pinned SHA-256 fingerprints
   - `data/vintages.json` - pinned data vintages
   - `data/fundamentals_vintages.json` - E029 fundamentals snapshot

## Current State

- Research phase complete (E001–E043)
- All experiment drivers committed
- Verification suite operational
- No active verification run in progress