# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T01:47:05Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
```bash
# Fast convention-robustness check + template validation
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Key Integrity Notes
- `experiments/*.json` are canonical research artifacts
- Verification suite backs up goldens to `.verify_snapshot/` and restores after
- Never leave verification half-finished; use `--restore-only` to recover
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard baseline integrity
- Cache coverage enforced via `scripts/check_data_coverage.py` (pinned in `ledger/data_baseline.json`)

## Reproducibility
- Seed: Always `SEED=42` (walk-forward + placebo RNG)
- Data: Cached parquet in `data/` (gitignored except pinned vintages)
- Dependencies: `pip install -r requirements.txt`
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`

## Next Session Starting Point
No active task. Ready for new research, verification runs, or ledger updates.