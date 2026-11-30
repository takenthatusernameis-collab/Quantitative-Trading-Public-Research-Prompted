# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T13:07:06Z
**Session ID**: Initial handoff for next session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Key Artifacts
- **Golden files**: `experiments/*.json` — canonical research artifacts (never modified by verification)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` — documents surviving validated strategies
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Baseline integrity**: `ledger/golden_baseline.json` (SHA-256 fingerprints), `ledger/data_baseline.json`

## Verification Suite Notes
- `run_all_verification.py` backs up goldens to `.verify_snapshot/` before re-running and restores them afterward
- Never leave a verification run half-finished — use `--restore-only` to recover if interrupted
- `scripts/check.sh` runs: `check_goldens_clean.py` + `check_golden_baseline.py` + `test_portfolio_opt.py` + convention robustness
- Cache coverage is enforced: `scripts/check_data_coverage.py` validates all data download call sites

## Current State
- Research phase complete (E001–E043)
- All experiment drivers committed
- Golden baseline pinned and verified
- E041/E042 optimizer determinism fixed (E050 exact active-set enumeration)
- E029 fundamentals snapshot pinned (offline-reproducible)
- E030 16-ETF panel committed (bit-reproducible)

## Next Session Suggestions
1. Run `make check` to verify baseline integrity
2. Run `make verify-quick` for fast verification
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy statuses
4. Review any open issues in the ledger (E049 optimizer determinism, E045 E029 snapshot, E048 E030 panel)