# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-30T05:33:29Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative-Trading-Public-Research-Prompted (Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data)

## Project Status
- **Research phase:** Complete (E001–E043)
- **Surviving validated strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden artifacts:** `experiments/*.json` (canonical baseline, SHA-256 pinned in `ledger/golden_baseline.json`)
- **Data cache:** `data/` (gitignored except pinned vintages 2026-10-12, 2026-10-11; fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`)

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

## Critical Integrity Notes
- **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores them after. Use `--restore-only` to recover if interrupted.
- **Golden baseline** is pinned in `ledger/golden_baseline.json` — do not re-pin without ledger entry.
- **Data coverage** is enforced: every `data.download()` call site must have a committed cache file matching `ledger/data_baseline.json`.
- **Optimizer determinism** (ledger E049/E050): tangency QP uses exact active-set enumeration (bit-reproducible). Do not re-pin E041/E042 to silence tolerance — there is none.

## Verification Suite Behavior
- `verify-quick`: Re-executes 8 drivers in 5a block (E012, E023, E024 --merge, E027, E035, E037, E039, E042-lead)
- `verify-extended`: Adds 18 committed drivers, compares to committed goldens (numeric_tol=1e-4, no structural drift)
- `verify-full`: Adds E042 n_sim=50 + 96-config sensitivity grid
- **All 18 extended drivers reproduce with 0 differences** (measured 2026-11-23T05:17Z, numpy 2.5.4, scipy 1.18.1)

## Dependencies
```bash
pip install -r requirements.txt  # numpy, pandas, scipy, pyarrow, statsmodels, yfinance
# cvxpy/cvxopt optional; optimizer falls back to scipy.optimize
```

## Lint / Format
- No separate linter configured
- Use `python3 -m py_compile` on changed files
- Core scripts and drivers checked by verification suite (py_compile + reproducibility)