# Agentic Work Session Handoff

**Timestamp**: 2026-12-10T13:10:45Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Session Context

This is a quantitative research repository covering 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands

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

## Important Notes

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Do not commit verification output**: If a run is interrupted, restore before committing (`run_all_verification.py --restore-only`)
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Baseline Integrity

The verification suite overwrites `experiments/*.json` while re-running drivers and restores them afterwards. A verification run must never be left half-finished:

- Backup lives in `.verify_snapshot/` with `ACTIVE.json` marker
- `scripts/check_goldens_clean.py` fails when tracked artifacts differ from HEAD
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- `scripts/check_golden_baseline.py` compares artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`

## Next Steps

Review the research ledger (`ledger/RESEARCH_LEDGER.md`) for surviving validated strategies and their promotion status. Consider running verification commands to confirm reproducibility before proceeding with new experiments or analysis.