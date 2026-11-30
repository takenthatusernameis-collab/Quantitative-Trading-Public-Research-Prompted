# Agentic Work Session Handoff — Initial Task Message

**Timestamp (UTC)**: 2026-11-30T13:10:22Z
**Session**: Handoff for next agentic work session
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

## Next Session — Initial Task

1. Run `make check` to verify baseline integrity and environment health
2. If `make check` passes, run `make verify-quick` to confirm driver reproducibility
3. Review `ledger/RESEARCH_LEDGER.md` for current strategy statuses and open items (E049, E045, E048)
4. If picking up new work, pre-register any new experiment with gates, falsification expectations, and sensitivity grid before execution

## Notes

- Always use `SEED=42` for reproducibility
- Never commit verification output; restore goldens before committing (`run_all_verification.py --restore-only`)
- Replacing a golden artifact requires re-pinning (`python3 scripts/check_golden_baseline.py --update`) and recording in the ledger
