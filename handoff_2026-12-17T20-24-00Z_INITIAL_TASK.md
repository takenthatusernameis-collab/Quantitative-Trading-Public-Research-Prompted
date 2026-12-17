# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T20:34:35Z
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

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
#   or
make verify

# Skip slow batch/regression steps (convention only)
SEED=42 python3 run_all_verification.py --skip-slow

# Recover the golden artifacts after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Notes for Next Session

- **Golden artifacts**: `experiments/*.json` are canonical research artifacts. The verification suite backs them up before re-running and restores them afterward.
- **Never leave verification half-finished**: Use `--restore-only` if interrupted.
- **Reproducibility**: Always use `SEED=42` (walk-forward + placebo RNG).
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`.
- **Baseline integrity**: `scripts/check_golden_baseline.py` compares tracked artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`. Never re-pin as side effect of verification.
- **CI gate**: Template at `.github/workflow-templates/verification-gate.yml` — must be created manually via GitHub UI.

## Recent Context

- E041/E042 optimizer determinism fixed via E050 (exact KKT active-set enumeration, commit `72dc947`)
- E029 offline-reproducible since 2026-10-20 (fundamentals snapshot pinned)
- E030 reproduces with 0 differences since 2026-10-20 (16-ETF panel committed)
- All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z)