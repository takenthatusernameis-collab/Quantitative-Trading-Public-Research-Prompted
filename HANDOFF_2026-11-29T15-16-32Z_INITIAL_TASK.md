# Agent Handoff - 2026-11-29T16:17:39Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043), surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Key Commands
```bash
# Quick checks
SEED=42 bash scripts/check.sh          # Convention robustness (~seconds)
SEED=42 python3 run_all_verification.py --skip-slow  # Skip slow steps

# Verification tiers
SEED=42 python3 run_all_verification.py              # Quick (~8 min)
SEED=42 python3 run_all_verification.py --extended   # Extended (~21 min)
SEED=42 python3 run_all_verification.py --full       # Full (~15 min, n_sim=50)

# Recovery
SEED=42 python3 run_all_verification.py --restore-only
```

## Critical Notes
- **Golden files**: `experiments/*.json` are canonical artifacts — verification overwrites then restores them
- **Never leave verification half-finished** — use `--restore-only` or `git checkout -- experiments/` if interrupted
- **Seed**: Always `SEED=42` for reproducibility
- **Data**: Cached in `data/` (gitignored except pinned vintages 2026-10-11/12)
- **E029/E030**: Offline-reproducible since 2026-10-20 (pinned fundamentals/ETF panel)
- **Optimizer**: Exact KKT active-set enumeration (E050 fix) makes E041/E042 bit-reproducible

## Last Known State
- All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z)
- `ledger/golden_baseline.json` pins authoritative SHA-256 fingerprints
- `ledger/data_baseline.json` pins data cache SHA-256s

## Next Steps (if continuing)
1. Run `SEED=42 bash scripts/check.sh` to verify baseline integrity
2. Choose verification tier based on time budget
3. Check `ledger/RESEARCH_LEDGER.md` for surviving strategy documentation