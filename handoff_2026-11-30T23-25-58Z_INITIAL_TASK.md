# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T00:30:14Z
**Session ID**: Initial handoff for next session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands for Next Session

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

## Critical Notes

1. **Never leave verification half-finished** - it overwrites `experiments/*.json` and must restore them. Use `--restore-only` if interrupted.
2. **Golden baseline integrity** - `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement.
3. **Data cache coverage** - All data inputs must be pinned in `ledger/data_baseline.json`. Unpinned inputs = live network downloads (non-reproducible).
4. **SEED=42** - Always use this for reproducibility (walk-forward + placebo RNG).

## Current State

- Research phase: COMPLETE (E001–E043)
- Verification suite: Available via `run_all_verification.py`
- Ledger: `ledger/RESEARCH_LEDGER.md` contains all experiment dispositions
- Data: Cached parquet in `data/` (gitignored except pinned vintages)

## Next Steps for New Session

1. Run `make check` to verify baseline integrity
2. Run `make verify-quick` for fast verification
3. Check `ledger/RESEARCH_LEDGER.md` for current experiment status
4. Any new experiments must follow pre-registration protocol