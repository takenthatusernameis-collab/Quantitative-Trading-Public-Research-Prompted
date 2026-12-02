# Agentic Work Session Handoff

**Timestamp:** 2026-12-02T15:49:39Z
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Workspace:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Project Status
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- Golden artifacts in `experiments/*.json` are canonical baselines

## Verification Commands
```bash
# Fast convention-robustness check (~seconds)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
```

## Key Conventions
- **Seed:** Always `SEED=42` (walk-forward + placebo RNG)
- **Convention:** Close-to-close v1.2.3 primary; overnight decomposition reported alongside
- **Data:** Cached parquet in `data/` (gitignored except pinned vintages)
- **Cache coverage enforced:** `scripts/check_data_coverage.py` validates all download call sites
- **Golden integrity:** `scripts/check_goldens_clean.py` + `scripts/check_golden_baseline.py` in `scripts/check.sh`

## Critical Notes
- Verification overwrites `experiments/*.json` and restores after — never leave a run half-finished
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Never re-pin goldens to silence tolerance violations; only re-pin for deliberate code changes (recorded in ledger)
- Optimizer uses exact KKT active-set enumeration (E050 fix) for bit-reproducibility
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json` (offline-reproducible)
- E030 16-ETF panel committed (pinned 2026-10-20)

## Next Session Suggestions
1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Run `SEED=42 python3 run_all_verification.py` for quick verification
3. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion gates