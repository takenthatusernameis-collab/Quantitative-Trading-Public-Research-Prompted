# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T14:42:21Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch**: main (clean, no uncommitted changes)

---

## Project Status Summary

**Research Phase**: Complete (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Key Verification Commands

```bash
# Fast convention-robustness check (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Critical Baseline Integrity Notes

- **Golden files**: `experiments/*.json` are canonical research artifacts
- **Verification suite overwrites them** during re-run and restores afterward
- **Never leave a verification run half-finished** — use `--restore-only` to recover
- **Baseline pinned in**: `ledger/golden_baseline.json` (SHA-256 fingerprints)
- **Data cache coverage enforced**: `scripts/check_data_coverage.py` validates all download call sites
- **Offline**: verification suite runs with `QUANT_RESEARCH_OFFLINE=1`

## Reproducibility Requirements

- **Seed**: Always use `SEED=42`
- **Convention**: Close-to-close v1.2.3 primary; overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt`

## Recent Key Fixes (from ledger)

- **E050** (commit `72dc947`): Exact KKT active-set enumeration as primary tangency solver — closed ill-conditioned-QP drift for E041/E042
- **E048**: E030 16-ETF panel now committed; E029 fundamentals pinned in `data/fundamentals/`
- **E049**: Optimizer determinism fixed — validates on problem constraints, not solver exit status

## Individual Experiment Drivers (Committed)

```
experiments/run_e011.py  # momentum factor
experiments/run_e012.py  # mean reversion
...
experiments/run_e042.py  # min-var confirmatory (PARTIAL)
experiments/run_e043.py  # final synthesis
```

## Handoff Instructions for Next Session

1. **Run `make check` first** to verify baseline integrity before any work
2. **Check `ledger/RESEARCH_LEDGER.md`** for current strategy dispositions
3. **Any new experiment** requires pre-registration with falsification expectations
4. **Never commit verification output** — restore goldens with `--restore-only` if interrupted
5. **No active task assigned in this session** — pick up from the existing baseline above
6. **CI workflow** must be created manually via GitHub UI (template at `.github/workflow-templates/verification-gate.yml`)

---

*This handoff was created automatically at session start. Update as work progresses.*