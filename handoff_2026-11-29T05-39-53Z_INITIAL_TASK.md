# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T05:41:13Z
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

## Key Files to Review
- `AGENTS.md` - Project commands, conventions, and reproducibility guidelines
- `ledger/RESEARCH_LEDGER.md` - Documented surviving validated strategies
- `experiments/*.json` - Canonical research artifacts (golden files)
- `scripts/check.sh` - Fast convention-robustness check
- `run_all_verification.py` - Main verification suite

## Important Notes
- Always use `SEED=42` for reproducibility
- Golden files in `experiments/` are committed artifacts - never commit verification output
- If verification is interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` to recover
- Cache coverage is enforced - all data inputs must be pinned in `ledger/data_baseline.json`
- The portfolio optimizer uses exact KKT active-set enumeration (E050 fix) for bit-reproducibility

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Run verification suite as needed (`verify-quick`, `verify-extended`, or `verify-full`)
4. Review any open issues or experiment extensions needed