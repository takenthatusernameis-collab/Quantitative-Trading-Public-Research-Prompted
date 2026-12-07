# Agentic Work Session Handoff

**Timestamp:** 2026-12-07T11:50:15Z
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Status Summary

**Research Phase:** COMPLETE (E001–E043)
**Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`

### Verification Commands (SEED=42 required for reproducibility)

```bash
# Fast convention-robustness check (~seconds, offline)
make check

# Quick full verification (~8 min)
make verify-quick

# Extended verification (~21 min; 18 additional drivers)
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity)
make verify-full
```

### Key Reproducibility Notes

- **Seed:** Always use `SEED=42` (walk-forward + placebo RNG)
- **Data:** Cached parquet in `data/` (gitignored except pinned vintages)
  - 2026-10-12 vintage pinned in `data/vintages.json`
  - 2026-10-11 vintage committed (E026/E028/E029/E030/E034/E036/E037)
  - E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- **Golden Files:** `experiments/*.json` are canonical artifacts
  - Verification suite backs up → re-runs → restores (never modifies baseline)
  - Recovery: `python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Critical Invariant:** Cache coverage enforced via `scripts/check_data_coverage.py` — every `data.download()` call site must resolve to a tracked, SHA-256-pinned cache file

### Known Drift / Determinism Notes (per ledger)

- **E041/E042 optimizer drift resolved** (ledger E050, commit `72dc947`): exact KKT active-set enumeration replaced SLSQP, making artifacts bit-reproducible (0 differences at 2026-11-23 measurement)
- **E029 offline-reproducible** since 2026-10-20 (fundamentals snapshot pinned)
- **E030 offline-reproducible** since 2026-10-20 (16-ETF panel committed)
- **Do NOT re-pin goldens** to silence tolerance violations — only deliberate code changes warrant re-pinning, recorded in ledger first

### Baseline Integrity Guards

1. `scripts/check_goldens_clean.py` — compares working tree `experiments/` vs HEAD (fails on mismatch, reports live run)
2. `scripts/check_golden_baseline.py` — compares tracked artifacts vs SHA-256 in `ledger/golden_baseline.json` (catches committed baseline replacement)
3. `tests/test_portfolio_opt.py` — validates optimizer answers on problem constraints, not solver exit status (prevents build-dependent gating)

### CI / Automation

- Workflow template at `.github/workflow-templates/verification-gate.yml` (maintainer must create via GitHub UI)
- Controller script restores `.github/workflows/` at checkpoints; agents cannot create workflows

---

## Next Session Suggested Starting Points

1. **Run verification suite** to confirm current state: `SEED=42 make verify-quick`
2. **Check ledger** for any new strategy validation entries: `cat ledger/RESEARCH_LEDGER.md`
3. **Review open issues** in GitHub if applicable
4. **Verify data coverage** before new experiments: `python3 scripts/check_data_coverage.py`

---

## Environment

- Python 3, dependencies in `requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)
- Optional: cvxpy/cvxopt (falls back to scipy.optimize)
- No separate linter; use `python3 -m py_compile` on changed files

---

*This handoff was created automatically at session start. Update as work progresses.*