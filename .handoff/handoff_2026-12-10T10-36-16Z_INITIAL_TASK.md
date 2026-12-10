# Agentic Work Session Handoff

**Timestamp**: 2026-12-10T10:36:16Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Initial Task for Next Session

Run the fast convention-robustness check to confirm environment integrity before any other work:

```bash
SEED=42 bash scripts/check.sh
#   or
make check
```

This is the first-class gate and must pass. If it reports a golden mismatch, fix it before committing — a checkpoint commit that captures verification output silently replaces the canonical baseline.

## Critical Integrity Notes

1. **Golden files**: `experiments/*.json` are canonical research artifacts. `run_all_verification.py` backs them up before re-running and restores them afterward — never leave a verification run half-finished. Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. **Baseline guards**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement. Replacing an artifact requires re-pinning (`python3 scripts/check_golden_baseline.py --update`).
3. **Cache coverage invariant**: `scripts/check_data_coverage.py` validates every data download call site; missing cache entries fail hard in offline mode (`QUANT_RESEARCH_OFFLINE=1`).
4. **Do not commit verification output**: Restore goldens before committing.
5. **Seed**: Always use `SEED=42`.

## Quick Start Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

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

- **Seed**: `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt` (cvxpy/cvxopt optional)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity (do this first).
2. Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions.
3. Review open ledger entries (E045, E048, E049, E050).
4. Run `make verify-quick` if baseline verification is needed.
5. Any new experiment must follow the pre-registration protocol with falsification expectations and sensitivity grid.

---
*This handoff was created automatically at session initialization.*
