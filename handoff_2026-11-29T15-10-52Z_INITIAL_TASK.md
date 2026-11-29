# Handoff: Initial Task for Next Agentic Work Session

**Timestamp:** 2026-11-29T15:10:52Z
**Session:** New agentic work session
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Project Status Summary

**Research Phase:** COMPLETE (E001–E043)
**Surviving Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
**Current Baseline:** Golden artifacts in `experiments/*.json` are canonical and pinned

---

## Verification Commands (Ready to Run)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

---

## Critical Integrity Notes (Read Before Running)

1. **Golden artifacts** in `experiments/` are **overwritten during verification** and **restored afterward** — never leave a verification run half-finished
2. **Recovery if interrupted:** `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
3. **Baseline pinning:** `ledger/golden_baseline.json` contains SHA-256 fingerprints — never re-pin as side effect of verification
4. **Data cache coverage enforced:** All `data.download()` call sites must have pinned parquet in `data/` matching `ledger/data_baseline.json`
5. **Offline reproducibility:** Run with `QUANT_RESEARCH_OFFLINE=1` — missing cache = hard failure

---

## Key Files to Reference

| File | Purpose |
|------|---------|
| `ledger/RESEARCH_LEDGER.md` | Complete experiment log with dispositions |
| `ledger/golden_baseline.json` | SHA-256 pins for all `experiments/*.json` |
| `ledger/data_baseline.json` | SHA-256 pins for all cached data files |
| `data/vintages.json` | Pinned data vintage (2026-10-12) |
| `data/fundamentals_vintages.json` | E029 fundamentals snapshot pin |
| `scripts/check_golden_baseline.py` | Validates experiments/ against golden pins |
| `scripts/check_data_coverage.py` | Validates data cache coverage |
| `tests/test_portfolio_opt.py` | Optimizer determinism guard (E049/E050 fix) |

---

## Recent Context (Last Session)

- Research phase complete; all 43 experiments executed and logged
- E050 fix (exact KKT active-set enumeration) landed — E041/E042 now bit-reproducible (0 differences)
- E029, E030 now fully offline-reproducible with pinned data
- Verification suite self-recovers from interrupted runs via `.verify_snapshot/`
- CI gate template at `.github/workflow-templates/verification-gate.yml` (maintainer must create actual workflow)

---

## Suggested Next Actions

1. **Run quick verification** to confirm baseline integrity: `SEED=42 python3 run_all_verification.py`
2. **If clean**, consider extended verification for structural match across all 26 committed drivers
3. **Review ledger** for any strategies needing confirmatory runs (sensitivity grid configs that cleared gates)
4. **Check data coverage** if adding new experiment drivers: `python3 scripts/check_data_coverage.py`

---

## Environment

- **Seed:** `SEED=42` (walk-forward + placebo RNG)
- **Python:** 3.x with numpy, pandas, scipy, pyarrow, statsmodels, yfinance
- **Optional:** cvxpy/cvxopt (fallback to scipy.optimize)
- **Convention:** Close-to-close primary (v1.2.3); overnight decomposition reported alongside

---

*This handoff is durable and timestamped. Next session should read this file first, then run `scripts/check.sh` to verify working tree integrity before any verification runs.*