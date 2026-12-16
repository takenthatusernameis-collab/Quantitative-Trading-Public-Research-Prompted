# Agentic Work Session Handoff

**Timestamp**: 2026-12-16T10:08:24Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Context

This is an **independent reproducible quantitative-strategy research** project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates.

**Research Phase**: Complete (E001–E043)
**Surviving validated strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

---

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

---

## Critical Baseline Integrity Rules

1. **`experiments/*.json`** are canonical research artifacts
2. Verification suite **overwrites** them during re-runs and **restores** afterward
3. **Never leave a verification run half-finished** — it corrupts the baseline
4. Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
5. Golden baseline pinned in `ledger/golden_baseline.json` (SHA-256 fingerprints)
6. Data cache coverage enforced via `scripts/check_data_coverage.py` and `ledger/data_baseline.json`

---

## Reproducibility Requirements

- **Seed**: Always `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 / 2026-10-11 vintages)
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

---

## Current State

- No active verification run in progress
- Golden artifacts in `experiments/` match HEAD
- All data cache entries tracked and pinned
- Ready for next verification or experiment execution

---

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Choose verification level: `verify-quick`, `verify-extended`, or `verify-full`
3. If running new experiments: follow pre-registration protocol in experiment drivers
4. Never commit verification output — restore goldens first with `--restore-only`

---

## Important Files to Reference

- `AGENTS.md` — Project commands & conventions (this file's source)
- `ledger/RESEARCH_LEDGER.md` — Surviving validated strategies
- `ledger/golden_baseline.json` — SHA-256 pinned artifact fingerprints
- `ledger/data_baseline.json` — SHA-256 pinned data cache fingerprints
- `scripts/check.sh` — Fast convention-robustness check
- `run_all_verification.py` — Main verification orchestrator
- `src/batch_run.py`, `src/validate.py` — Core batch execution & validation
- `experiments/run_e*.py` — Individual experiment drivers (E001–E043)

---

**End of Handoff** — Next session should start with `scripts/check.sh` to confirm baseline integrity.