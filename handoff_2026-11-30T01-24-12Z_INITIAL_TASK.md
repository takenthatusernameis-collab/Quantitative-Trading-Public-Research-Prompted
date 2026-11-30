# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T01:24:12Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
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

## Key Notes
- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/`.
- **Do not commit verification output**: If run interrupted, restore with `run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Baseline integrity**: `scripts/check_golden_baseline.py` compares artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`. Never re-pin as side effect of verification.

## Recent State
- Extended verification reports 0 differences across all 18 extended drivers (measured 2026-11-23T05:17Z)
- E041/E042 ill-conditioned-QP drift resolved by E050 fix (exact KKT active-set enumeration, commit `72dc947`)
- E029 offline-reproducible since 2026-10-20 (fundamentals snapshot pinned)
- E030 reproduces with 0 differences since 2026-10-20 (16-ETF panel committed)

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Run `SEED=42 python3 run_all_verification.py --skip-slow` for quick convention check
3. Consult `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Any new experiments require pre-registration with falsification expectations
