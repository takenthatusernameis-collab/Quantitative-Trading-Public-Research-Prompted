# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T00:37:26Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Status

**Research Phase**: Complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- All experiments pre-registered with falsification expectations and promotion gates
- Negative results recorded honestly (REJECTED / PARTIAL) with evidence

## Key Artifacts

- **Golden files**: `experiments/*.json` (canonical research artifacts, committed)
- **Data cache**: `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- **Fundamentals snapshot**: `data/fundamentals/` per `data/fundamentals_vintages.json` (E029 offline-reproducible)
- **Ledger**: `ledger/RESEARCH_LEDGER.md`, `ledger/golden_baseline.json`, `ledger/data_baseline.json`

## Verification Commands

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

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

2. **Golden baseline pinned in `ledger/golden_baseline.json`** — `scripts/check_golden_baseline.py` compares working tree to these SHA-256 fingerprints. Re-pinning requires deliberate action (`--update`) and ledger entry.

3. **Cache coverage enforced** — `scripts/check_data_coverage.py` validates every `data.download()` call site resolves to a committed, SHA-256-pinned cache file. Unpinned input = live download = non-reproducible.

4. **Optimizer determinism** (ledger E049/E050) — `src/portfolio_opt.py` validates on problem constraints, not solver exit status. Exact KKT active-set enumeration (E050 fix) makes E041/E042 bit-reproducible.

5. **Convention**: Close-to-close is v1.2.3 primary. Overnight decomposition reported alongside.

## Individual Experiment Drivers

```bash
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py  --universe large_liquid
SEED=42 python3 experiments/run_e025.py    # cointegration stat-arb (REJECTED)
SEED=42 python3 experiments/run_e041.py    # market-neutral portfolio (REJECTED)
SEED=42 python3 experiments/run_e042.py --n-sim 50  # min-var confirmatory (PARTIAL)
```

## Reproducibility

- **Seed**: Always `SEED=42` (walk-forward + placebo RNG)
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)
- **cvxpy/cvxopt**: Optional; falls back to `scipy.optimize`

---

## Next Session Guidance

Start with `SEED=42 bash scripts/check.sh` to verify environment integrity before any experimental work. Check `ledger/RESEARCH_LEDGER.md` for current disposition of all experiments. Any new experiment requires pre-registration with gates, falsification expectations, and sensitivity grid before execution.
