# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T07:39:03Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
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

## Key Integrity Notes
- `experiments/*.json` are canonical research artifacts
- Verification suite overwrites them while re-running and restores afterwards
- **Never leave a verification run half-finished** - use `--restore-only` to recover
- Golden baseline is pinned in `ledger/golden_baseline.json` - never re-pin without ledger entry
- Cache coverage is enforced: `scripts/check_data_coverage.py` validates all data inputs

## Current State
- Repository is clean and ready for next session
- All verification commands available via `make` targets
- Research phase complete; surviving strategies in ledger

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Use `make verify-quick` for fast validation or `make verify-extended` for full driver coverage

---
*This handoff was created automatically at session initialization.*