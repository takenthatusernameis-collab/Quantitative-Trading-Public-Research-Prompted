# Agentic Work Session Handoff

**Timestamp:** 2026-11-30T11:14:20Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase:** Complete (E001–E043)
- **Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts:** `experiments/*.json` (canonical baselines, git-tracked)
- **Data Cache:** `data/` (parquet, gitignored except pinned vintages 2026-10-11/12)

## Verification Commands

```bash
# Fast convention check (~seconds)
SEED=42 bash scripts/check.sh

# Quick verification (~8 min, 8 drivers)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min, 26 drivers + structural match)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
```

## Key Invariants

- **Seed:** Always `SEED=42` (walk-forward + placebo RNG)
- **Convention:** Close-to-close primary (v1.2.3), overnight reported alongside
- **Golden Files:** Never modified by verification (backed up to `.verify_snapshot/`, restored after)
- **Cache Coverage:** Enforced via `scripts/check_data_coverage.py` (SHA-256 pinned in `ledger/data_baseline.json`)
- **Optimizer Determinism:** Exact KKT active-set enumeration (E050 fix, commit `72dc947`) — bit-reproducible across builds

## Recent Critical Fixes (Ledger)

- **E049:** Optimizer exit-status gating removed; validate on constraints only (`tests/test_portfolio_opt.py`)
- **E050:** Exact active-set tangency solver → bit-reproducible E041/E042 (0 diffs at 2026-11-23T05:17Z)
- **E048:** E030 16-ETF panel committed + re-pinned (offline reproducible)
- **E045:** E029 fundamentals snapshot pinned in `data/fundamentals/` (offline reproducible)

## Next Session Guidance

1. Run `SEED=42 bash scripts/check.sh` first to verify baseline integrity
2. If clean, choose verification tier (`verify-quick` / `verify-extended` / `verify-full`)
3. **Never commit verification output** — use `--restore-only` if interrupted
4. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
5. All experiment drivers in `experiments/run_e*.py` with `--help` for options

## Offline Mode

```bash
QUANT_RESEARCH_OFFLINE=1 SEED=42 python3 experiments/run_e042.py --n-sim 2
```

## Dependencies

```bash
pip install -r requirements.txt  # numpy, pandas, scipy, pyarrow, statsmodels, yfinance
# cvxpy/cvxopt optional (fallback to scipy.optimize)
```