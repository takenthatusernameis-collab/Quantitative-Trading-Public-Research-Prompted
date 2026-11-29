# Handoff — 2026-11-29T12:10:13Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git Status**: Clean repo, verification suite functional

## Key Artifacts
- **Golden files**: `experiments/*.json` (canonical baselines, git-tracked)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (dispositions E001–E050)
- **Data cache**: `data/` (gitignored except pinned vintages 2026-10-11, 2026-10-12)
- **Fundamentals pin**: `data/fundamentals/` per `data/fundamentals_vintages.json` (E029 offline-reproducible)

## Verification Commands (SEED=42)
```bash
# Fast check (~seconds)
make check

# Quick verify (~8 min, 8 drivers + batch + validate + E042 n_sim=2)
make verify-quick

# Extended verify (~21 min, +18 drivers, structural match)
make verify-extended

# Full verify (~15 min, E042 n_sim=50 + 96-config grid)
make verify-full

# Convention robustness only
make verify
```

## Critical Integrity Notes
1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. Use `--restore-only` to recover if interrupted.
2. **Golden baseline pinned** in `ledger/golden_baseline.json` (SHA-256). `check_golden_baseline.py` guards against committed replacements.
3. **Data coverage invariant** — every `data.download()` call site must have a tracked, SHA-pinned cache file (`ledger/data_baseline.json`).
4. **Optimizer determinism** (ledger E049/E050): `src/portfolio_opt.py` validates on constraints, not solver exit status. Exact KKT active-set enumeration (commit `72dc947`) makes E041/E042 bit-reproducible.
5. **Do not re-pin to silence tolerance violations** — only re-pin for deliberate code changes recorded in ledger first.

## Current State
- No active verification run (no `.verify_snapshot/ACTIVE.json`)
- All drivers reproduce (extended: 18/18 with 0 differences at 2026-11-23T05:17Z)
- E029, E030, E041, E042 drift issues resolved via pinned data + exact solver

## Next Steps (if continuing)
- Run `make verify-quick` to confirm baseline integrity
- Check `ledger/RESEARCH_LEDGER.md` for any pending confirmatory runs
- Review sensitivity grids for configs that cleared gates (require dedicated pre-registered confirmatory + placebo before promotion)

## Environment
- Python 3, deps in `requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)
- cvxpy/cvxopt optional (fallback to scipy.optimize)
- Offline mode: `QUANT_RESEARCH_OFFLINE=1` (enforced by verification suite)