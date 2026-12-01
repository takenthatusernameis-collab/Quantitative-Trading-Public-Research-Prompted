# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T02:25:26Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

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

## Key Notes for Next Session

- **Golden artifacts**: `experiments/*.json` are canonical baselines. Verification overwrites and restores them — never leave a verification run half-finished.
- **Recovery**: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Seed**: Always use `SEED=42` for reproducibility
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). Cache coverage is enforced invariant via `scripts/check_data_coverage.py`.
- **Optimizer**: Uses exact KKT active-set enumeration (E050 fix) for bit-reproducibility across environments.

## Current State

No active verification run detected. Repository is at clean baseline ready for next task. Start with `make check` to verify environment integrity.
