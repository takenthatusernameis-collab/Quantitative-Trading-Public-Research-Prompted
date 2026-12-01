# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T13:13:53Z
**Session**: Initial task message for next agentic work session
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project Status

**Research Phase**: COMPLETE (Experiments E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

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

## Key Artifacts

- **Golden files**: `experiments/*.json` (committed canonical artifacts)
- **Data cache**: `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- **Fundamentals**: `data/fundamentals/` (pinned per `data/fundamentals_vintages.json`)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (surviving strategies with gates/evidence)
- **Golden baseline**: `ledger/golden_baseline.json` (SHA-256 fingerprints)
- **Data baseline**: `ledger/data_baseline.json` (SHA-256 for cache coverage)

## Critical Integrity Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If interrupted: `SEED=42 python3 run_all_verification.py --restore-only`
2. **Baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement
3. **Cache coverage invariant**: `scripts/check_data_coverage.py` enforces all driver inputs are pinned
4. **Optimizer determinacy**: `src/portfolio_opt.py` validates on constraints, not solver exit status (ledger E049/E050)

## Next Steps for New Session

- Run `make check` to verify environment integrity
- Run `make verify-quick` to confirm reproducibility
- Consult `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion gates
- Any new experiments require pre-registration with falsification expectations

## Reproducibility

- **Seed**: Always `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close v1.2.3 primary; overnight decomposition reported alongside
- **Dependencies**: `pip install -r requirements.txt` (cvxpy/cvxopt optional)

---

*This handoff was created at session start to provide durable context for the next agentic work session.*