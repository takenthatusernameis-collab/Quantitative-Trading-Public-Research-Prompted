# Handoff Document — Quantitative Trading Research Project
**Timestamp:** 2026-12-17T22:57:07Z
**Session:** Post-verification completion
**Git Commit:** 510b7ef799eddb195eeb4b5d4923e7867b07396f
**Working Tree:** Clean

---

## Project State Summary

**Research Phase: COMPLETE** (E001–E043)
All 39 experiments executed, validated, and documented.
Verification suite: **ALL PASS** (check.sh, convention robustness, verify-quick)

---

## Surviving Validated Strategies (from FINAL_SUMMARY.json)

| Experiment | Strategy | Universe | OOS Sharpe (c2c) | OOS Sharpe (overnight) | Beta vs SPY | Status |
|------------|----------|----------|------------------|------------------------|-------------|--------|
| E010/E015 | TSM Pure (Equity Flagship) | large_liquid (130) | 1.724 | 2.141 | 0.90 | VALIDATED — equity flagship |
| E012/E013 | Dollar-Neutral Low-Beta Sort | large_liquid (130) | 1.053 | 1.289 | -0.035 | VALIDATED — equity market-neutral |
| E018 | Futures TSM 18m | 16 futures contracts | 0.841 | — | -0.010 | VALIDATED — cross-asset trend |
| E017 | Futures Carry (Roll Yield) | 16 futures contracts | 0.472 | — | 0.014 | NEAR-SIGNIFICANT — diversifier candidate |
| E022 | Macro Momentum (Brooks 2017) | SPY/IEF/GLD | 0.006 | 0.428 | -0.011 | REJECTED standalone; retained as diversifier |

**Key Finding:** No promoted strategy survives v1.2.3 convention-aligned gates as a **market-neutral total portfolio**. The only surviving market-neutral strategy is DN low-beta (E012/E013).

---

## Rejected / Data-Infeasible Summary

- **Stat-arb:** E021 (distance, 0.315 Sharpe, z=0.77), E025 (cointegration, -0.573 Sharpe, z=-0.86) — honest negatives
- **Fundamental factors (E029, E031, E032, E033):** DATA-INFEASIBLE — yfinance quarterly fundamentals only ~6 quarters vs ~50 required
- **E026 Equity Carry:** Near-miss placebo z (2.997 vs 3.0 threshold)
- **E027 IVOL:** Fails beta (0.203) and bear Sharpe (-0.207)
- **E028 Crypto TSM:** High SPY beta (0.877), long-only risk-on
- **E030 Multi-Asset TSM:** Beta 0.532, bear Sharpe -1.421
- **E034 Cross-Asset TSM:** Beta 0.282 (>0.2), bear Sharpe -1.54
- **E035 Liquidity (Amihud):** Convention-fragile, parameter-fragile
- **E036 Realized Vol:** Beta 0.633, bear Sharpe -0.908
- **E037 Portfolio Integration:** Beta 0.512, bear Sharpe -1.79
- **E039 Extended Macro:** Themes collinear, degrades edge

---

## Verification Commands (All Passing)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Individual experiment commands
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py --universe large_liquid
SEED=42 python3 experiments/run_e025.py    # cointegration stat-arb (REJECTED)
SEED=42 python3 experiments/run_e041.py    # market-neutral portfolio (REJECTED)
SEED=42 python3 experiments/run_e042.py --n-sim 50  # min-var confirmatory (PARTIAL)
```

---

## Critical Reproducibility Notes

1. **Seed:** Always `SEED=42` (walk-forward + placebo RNG)
2. **Data:** Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
   - 2026-10-12 vintage pinned in `data/vintages.json`
   - 2026-10-11 vintage committed (E026/E028/E029/E030/E034/E036/E037 request that end date)
   - **E029 fundamentals separately pinned** in `data/fundamentals/` per `data/fundamentals_vintages.json`
3. **Cache coverage invariant:** `scripts/check_data_coverage.py` enforces every `data.download()` call site has a tracked, SHA-256-pinned cache file (see `ledger/data_baseline.json`)
4. **Golden files:** `experiments/*.json` are canonical artifacts. Verification suite backs them up before re-running and restores after — baseline never modified by verification
5. **Optimizer determinism (ledger E049/E050):** `src/portfolio_opt.py` validates solver answer on problem constraints, never on solver exit status. Exact KKT active-set enumeration (E050 fix) makes artifacts bit-reproducible across environments

---

## Next Steps / Open Questions for Future Work

1. **Market-neutral total portfolio:** No strategy promoted as market-neutral total portfolio. DN low-beta is the only market-neutral equity strategy. Consider:
   - Blending validated strategies with explicit risk budgeting
   - Adding futures carry (E017) and macro momentum (E022) as diversifiers
   - Exploring cross-asset risk parity on surviving edges

2. **Data expansion:** All free public data sources (yfinance) exhausted for 2014-2026. Next step would require:
   - Paid fundamentals (Compustat, FactSet, etc.) for E029/E031/E032/E033
   - Options data for variance risk premium (E024)
   - Higher-frequency data for microstructure anomalies

3. **Production considerations:**
   - Execution cost modeling beyond 0.05% + 0.02% slippage
   - Capacity analysis for TSM Pure (130 tickers, 6.4% daily turnover)
   - Regime detection for strategy allocation

4. **Experiment drivers E041, E042, E043:** Committed but REJECTED/PARTIAL. E042 min-var confirmatory (PARTIAL) has sensitivity grid — a config clearing gates would need dedicated pre-registered confirmatory run with full placebo before promotion.

---

## Key Files to Review

- `ledger/RESEARCH_LEDGER.md` — Full experiment log with gates, falsification expectations, decisions
- `experiments/FINAL_SUMMARY.json` — Machine-readable summary of all 39 experiments
- `experiments/VERIFICATION_FINAL.json` — Verification run receipt
- `scripts/check.sh` — Fast convention-robustness check (run this first)
- `run_all_verification.py` — Full verification suite
- `src/portfolio_opt.py` — Optimizer with exact active-set enumeration (E050 fix)
- `tests/test_portfolio_opt.py` — Tests pinning optimizer determinism rule

---

## Handoff Instructions for Next Session

1. **Start with:** `SEED=42 bash scripts/check.sh` — confirms baseline integrity
2. **Run:** `SEED=42 python3 run_all_verification.py` — full quick verification
3. **Check:** `git status` — should be clean, no uncommitted changes to `experiments/*.json`
4. **Review:** `ledger/RESEARCH_LEDGER.md` for context on any experiment
5. **Propose:** New pre-registered experiment with falsification expectations before execution

**Do not commit verification output.** If a run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`.

---

**End of Handoff**