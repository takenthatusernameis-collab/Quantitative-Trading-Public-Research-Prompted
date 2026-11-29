# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T00:53:46Z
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

## Key Notes
- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are committed artifacts. `run_all_verification.py` backs them up before re-running and restores them afterward.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029's fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`.
- **Baseline Integrity**: Verification suite overwrites golden files while running and restores them afterwards. A run must never be left half-finished.
- **Recovery**: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

## Current State
- No active verification run in progress
- Golden artifacts should match HEAD
- Ready for next verification or experiment task

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment and baseline integrity
2. Choose verification level based on need:
   - `make verify` - convention robustness only (fastest)
   - `make verify-quick` - quick full verification (~8 min)
   - `make verify-extended` - extended with 18 more drivers (~21 min)
   - `make verify-full` - full with E042 n_sim=50 + sensitivity grid (~15 min)
3. Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies
4. Review `scripts/check_golden_baseline.py` and `scripts/check_goldens_clean.py` for baseline guards