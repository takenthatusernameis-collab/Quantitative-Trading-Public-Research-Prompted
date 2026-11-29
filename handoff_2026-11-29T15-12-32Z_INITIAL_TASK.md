# Handoff: Initial Task for Next Agentic Work Session

**Timestamp:** 2026-11-29T15:12:32Z
**Session:** New agentic work session (fresh start)
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Repo HEAD:** `5af2bb6f` (chore(kilo): checkpoint agent session)

---

## TL;DR — What to do first

1. Read this file end-to-end.
2. Run the fast integrity check: `SEED=42 bash scripts/check.sh`
   - Must pass with the working tree clean (only `.pyc` caches may differ).
   - If it reports a golden mismatch, **stop** and restore the baseline before doing anything else (see "Recovery" below).
3. Then pick a task from "Suggested Next Actions".

---

## Project Status Summary

- **Research Phase:** COMPLETE (E001–E043 executed and logged).
- **Surviving Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`.
- **Canonical Baseline:** Golden artifacts in `experiments/*.json` are authoritative and SHA-256-pinned in `ledger/golden_baseline.json`.
- **Standing disposition:** The committed golden is the record; never re-pin as a side effect of running verification.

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

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
```

---

## Critical Integrity Notes (Read Before Running)

1. **Golden artifacts are overwritten during verification and restored afterward.** Never leave a verification run half-finished.
2. **Recovery if interrupted:**
   - `SEED=42 python3 run_all_verification.py --restore-only`, or
   - `git checkout -- experiments/`, or
   - if `HEAD` already carries a captured run, restore the pinned artifact: `git checkout <commit> -- experiments/<file>` where `<commit>` is the last one whose SHA-256 matches `ledger/golden_baseline.json`.
3. **Baseline pinning:** `ledger/golden_baseline.json` holds SHA-256 fingerprints. Re-pin only for a *deliberate* code change that alters a published number, and record it in the ledger first (E050 precedent). Never re-pin to silence a tolerance violation.
4. **Data cache coverage is enforced:** every `data.download()` call site must have a git-tracked parquet in `data/` matching `ledger/data_baseline.json`. Add inputs with `python3 scripts/check_data_coverage.py --update`.
5. **Offline reproducibility:** verification runs with `QUANT_RESEARCH_OFFLINE=1`; a missing cache entry fails hard instead of silently downloading.
6. **Do not commit verification output.** If a run is interrupted, the working tree holds driver output instead of goldens — restore before committing.

---

## Key Files to Reference

| File | Purpose |
|------|---------|
| `ledger/RESEARCH_LEDGER.md` | Complete experiment log with dispositions |
| `ledger/golden_baseline.json` | SHA-256 pins for all `experiments/*.json` |
| `ledger/data_baseline.json` | SHA-256 pins for all cached data files |
| `data/vintages.json` | Pinned data vintage (2026-10-12) |
| `data/fundamentals_vintages.json` | E029 fundamentals snapshot pin |
| `scripts/check_goldens_clean.py` | Fails on tracked artifact drift vs HEAD / stale snapshot |
| `scripts/check_golden_baseline.py` | Validates `experiments/` against golden pins |
| `scripts/check_data_coverage.py` | Validates data cache coverage |
| `tests/test_portfolio_opt.py` | Optimizer determinism guard (E049/E050 fix) |
| `.github/workflow-templates/verification-gate.yml` | CI gate template (maintainer must create real workflow) |

---

## Recent Context (Last Session)

- Research phase complete; all 43 experiments executed and logged.
- E050 fix (exact KKT active-set enumeration as primary tangency solver, commit `72dc947`) landed — E041/E042 grid artifacts now bit-reproducible (0 differences at 2026-11-23T05:17Z measurement).
- E029 and E030 fully offline-reproducible with pinned data (goldens deliberately re-pinned to snapshots).
- Verification suite self-recovers from interrupted runs via repo-local `.verify_snapshot/` with an `ACTIVE.json` pid marker.
- CI gate cannot be created by automated agents (workflow permission + controller cleanup); use `make check` / `make verify` locally.

---

## Suggested Next Actions

1. **Confirm baseline integrity:** `SEED=42 bash scripts/check.sh` then `SEED=42 python3 run_all_verification.py`.
2. **If clean, run extended verification** for structural match across all 26 committed drivers: `SEED=42 python3 run_all_verification.py --extended`.
3. **Review the ledger** for any sensitivity-grid configs that cleared gates and may warrant a dedicated pre-registered confirmatory run with full placebo.
4. **Before adding any new experiment driver,** check data coverage: `python3 scripts/check_data_coverage.py` and pin any new input.

---

## Environment

- **Seed:** `SEED=42` (walk-forward + placebo RNG).
- **Python:** 3.x with numpy, pandas, scipy, pyarrow, statsmodels, yfinance (`pip install -r requirements.txt`).
- **Optional:** cvxpy/cvxopt (optimizer falls back to scipy.optimize when absent).
- **Convention:** Close-to-close is the v1.2.3 primary; overnight decomposition reported alongside every strategy.
- **Lint:** No separate linter; run `python3 -m py_compile` on changed files.

---

*This handoff is durable and timestamped (2026-11-29T15:12:32Z). The next session should read this file first, then run `scripts/check.sh` to verify working-tree integrity before any verification runs.*