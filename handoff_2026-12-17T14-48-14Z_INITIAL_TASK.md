# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T20:05:48Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research repository covering 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete.

**Surviving validated strategies** are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Verification Commands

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

## Critical Baseline Integrity Notes

- **Golden files**: `experiments/*.json` are canonical research artifacts
- Verification suite backs them up before re-running and restores afterward
- **Never leave a verification run half-finished** - it overwrites goldens during execution
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- `scripts/check_goldens_clean.py` compares working tree with HEAD
- `scripts/check_golden_baseline.py` compares tracked artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`
- **Never re-pin as side effect of verification** - committed golden is authoritative record

## Reproducibility Requirements

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Cache coverage**: Enforced invariant - `scripts/check_data_coverage.py` validates all download call sites
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Project Conventions

- **Pre-registration**: Every experiment driver has `pre_registered` JSON block + docstring
- **Multiple-testing discipline**: Sensitivity grids "reported, not gated"
- **Negative results**: Recorded honestly (REJECTED / PARTIAL) with evidence
- **Golden files**: Committed artifacts, never modified by verification

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Run verification suite if needed: `SEED=42 python3 run_all_verification.py --skip-slow` for convention-only check
4. Review any open issues or experiment extensions needed

## Important Files to Reference

- `AGENTS.md` - Project commands & conventions (this file's source)
- `ledger/RESEARCH_LEDGER.md` - Validated strategies and dispositions
- `ledger/golden_baseline.json` - SHA-256 fingerprints for golden artifacts
- `ledger/data_baseline.json` - SHA-256 fingerprints for data cache
- `scripts/check.sh` - Fast convention-robustness check
- `run_all_verification.py` - Main verification orchestrator