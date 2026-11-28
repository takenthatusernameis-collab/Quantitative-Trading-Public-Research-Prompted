# Handoff — 2026-11-28T23:43:08Z

## Project State
- **Repository**: Quantitative-Trading-Public-Research-Prompted
- **Phase**: Research complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- **Current working directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands for Next Session
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

## Important Notes
- **Seed**: Always use `SEED=42` for reproducibility.
- **Golden files**: `experiments/*.json` are canonical artifacts. Verification suite overwrites them temporarily and restores them.
- **If verification is interrupted**: Run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Baseline integrity**: See `AGENTS.md` section "Baseline Integrity" — never leave a verification run half-finished.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/`.

## Recent Context
- Research phase complete. All 43 experiments executed.
- Ledger updated with surviving strategies.
- Verification suite validates reproducibility across environments.

## Next Steps (if any)
- Review `ledger/RESEARCH_LEDGER.md` for final strategy dispositions.
- Run verification suite to confirm reproducibility before any commits.
- Consider extending research with new pre-registered experiments if desired.