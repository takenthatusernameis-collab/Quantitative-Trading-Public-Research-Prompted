# Handoff — Agentic Work Session

**Timestamp:** 2026-12-01T01:29:23Z
**Working Directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Research Phase:** Complete (E001–E043)
**Surviving Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`

## Quick Start Commands

```bash
# Convention robustness check + template validation (fast, offline)
SEED=42 bash scripts/check.sh
# or: make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
# or: make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or: make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
# or: make verify-full

# Individual experiments
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py --universe large_liquid
SEED=42 python3 experiments/run_e025.py    # cointegration stat-arb (REJECTED)
SEED=42 python3 experiments/run_e041.py    # market-neutral portfolio (REJECTED)
SEED=42 python3 experiments/run_e042.py --n-sim 50  # min-var confirmatory (PARTIAL)
```

## Key Conventions

- **Seed:** Always `SEED=42` (walk-forward + placebo RNG)
- **Convention:** Close-to-close v1.2.3 primary; overnight decomposition reported alongside
- **Data:** Cached parquet in `data/` (gitignored except pinned 2026-10-12 / 2026-10-11 vintages)
- **Cache Coverage:** Enforced invariant — `scripts/check_data_coverage.py` validates all `data.download()` call sites
- **Golden Files:** `experiments/*.json` are canonical artifacts; verification backs up & restores them
- **Never commit verification output** — restore with `--restore-only` if interrupted

## Baseline Integrity Guards

1. `scripts/check_goldens_clean.py` — compares working tree `experiments/` vs HEAD (fails on mismatch, reports live run)
2. `scripts/check_golden_baseline.py` — compares tracked artifacts vs SHA-256 in `ledger/golden_baseline.json`
3. `scripts/check_data_coverage.py` — resolves all `data.download()` call sites, requires cache files exist + match `ledger/data_baseline.json`

## Optimizer Determinism (Ledger E049/E050)

- `src/portfolio_opt.py` validates solver answers on **problem constraints**, not solver exit status
- SLSQP status 8 ("Positive directional derivative") can occur at valid optimum — gating on it caused environment-dependent reproducibility
- **E050 fix:** Exact KKT active-set enumeration as primary tangency solver (commit `72dc947`) → bit-reproducible artifacts
- Do **not** re-pin E041/E042 to "silence" tolerance violations — no remaining violations exist; re-pin only for deliberate code changes recorded in ledger

## Extended Verification Drift Report (Reporting Only)

- `--extended` writes `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json` (gitignored, outside `experiments/`)
- Latest measurement (2026-11-23T05:17Z, numpy 2.5.4, scipy 1.18.1): **all 18 extended drivers reproduce with 0 differences**
- E041 drift (354 → 133 → 0 numeric differences) resolved by E050 exact solver
- E029 offline-reproducible since 2026-10-20 (fundamentals pinned in `data/fundamentals/`)
- E030 reproduces with 0 differences since 2026-10-20 (16-ETF panel committed)

## Dependencies

```bash
pip install -r requirements.txt
# numpy, pandas, scipy, pyarrow, statsmodels, yfinance
# cvxpy/cvxopt optional; optimizer falls back to scipy.optimize
```

## CI / Automation

- Template at `.github/workflow-templates/verification-gate.yml` with instructions in `VERIFICATION_GATE_TEMPLATE.md`
- Maintainer must create actual workflow via GitHub UI (controller restores/cleans `.github/workflows/`; GITHUB_TOKEN lacks `workflows` push)

---

**Next session should:** Run `SEED=42 bash scripts/check.sh` to verify environment health, then proceed with any pending verification or analysis tasks.