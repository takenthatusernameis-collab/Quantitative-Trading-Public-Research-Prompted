# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T20:33:57Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project State Summary

**Research Phase**: Complete (E001–E043)
**Surviving Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
**Golden Artifacts**: `experiments/*.json` (canonical baseline, SHA-256 pinned in `ledger/golden_baseline.json`)

---

## Key Verification Commands

| Command | Duration | Purpose |
|---------|----------|---------|
| `SEED=42 bash scripts/check.sh` | ~seconds | Convention robustness + template validation (offline) |
| `SEED=42 python3 run_all_verification.py` | ~8 min | Quick verification (8 drivers + batch + validate + E042 n_sim=2) |
| `SEED=42 python3 run_all_verification.py --extended` | ~21 min | Extended (26 drivers + structural match) |
| `SEED=42 python3 run_all_verification.py --full` | ~15 min | Full (E042 n_sim=50 + 96-config sensitivity grid) |
| `SEED=42 python3 run_all_verification.py --restore-only` | - | Restore golden artifacts after interrupted run |

---

## Critical Integrity Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. Use `--restore-only` if interrupted.
2. **Golden baseline is authoritative** — compare against `ledger/golden_baseline.json` SHA-256, not latest re-run.
3. **Data cache coverage enforced** — `scripts/check_data_coverage.py` validates all download call sites have pinned parquet in `data/` matching `ledger/data_baseline.json`.
4. **Optimizer determinism** — `src/portfolio_opt.py` validates on constraints, not solver exit status (ledger E049/E050).

---

## Recent Ledger Entries (Key Fixes)

- **E048** (2026-10-20): E030 16-ETF panel committed, golden re-pinned → 0 differences
- **E049** (2026-10-20): E041/E042 optimizer drift root-caused; SLSQP status-gating removed
- **E050** (2026-11-01): Exact KKT active-set enumeration as primary tangency solver → bit-reproducible artifacts (0 diffs confirmed 2026-11-23)

---

## Next Session Suggestions

- Run `SEED=42 bash scripts/check.sh` to verify working tree integrity before any changes
- If modifying drivers: re-run relevant verification tier and **restore goldens** before committing
- If adding data inputs: commit parquet + re-pin with `scripts/check_data_coverage.py --update`
- Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions before proposing new experiments

---

## Environment

- Python 3, dependencies in `requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)
- Optional: cvxpy/cvxopt (optimizer falls back to scipy)
- Data cache in `data/` (gitignored except pinned vintages 2026-10-11/2026-10-12)
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`

---

*This handoff is durable across sessions. Update as needed for significant state changes.*