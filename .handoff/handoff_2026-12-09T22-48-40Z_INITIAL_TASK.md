# Agentic Work Session Handoff

**Timestamp**: 2026-12-09T22:57:12Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research repository covering 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete.

**Key surviving validated strategies** are documented in `ledger/RESEARCH_LEDGER.md`.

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

## Critical Integrity Notes

1. **Golden files**: `experiments/*.json` are canonical research artifacts. The verification suite backs them up before re-running and restores them afterward — the baseline is never modified by verification.

2. **Never leave a verification run half-finished**: If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/` to recover.

3. **Cache coverage is enforced**: `scripts/check_data_coverage.py` validates every data download call site. Missing cache entries fail hard in offline mode (`QUANT_RESEARCH_OFFLINE=1`).

4. **Do not commit verification output**: Restore goldens before committing.

## Key Files to Understand

- `AGENTS.md` — Project commands, conventions, and verification protocols
- `ledger/RESEARCH_LEDGER.md` — Documented surviving strategies and experiment outcomes
- `ledger/golden_baseline.json` — SHA-256 fingerprints of canonical experiment artifacts
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `scripts/check.sh` — Fast convention-robustness check (first-class gate)
- `run_all_verification.py` — Main verification orchestrator
- `src/batch_run.py`, `src/validate.py` — Core batch execution and validation
- `experiments/run_e*.py` — Individual experiment drivers

## Reproducibility Requirements

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Run verification suite as needed: `make verify-quick` for fast feedback
4. Any new experiment must follow pre-registration protocol with falsification expectations

---
*This handoff was created automatically at session initialization.*