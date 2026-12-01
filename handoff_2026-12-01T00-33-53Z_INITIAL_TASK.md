# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T00:41:28Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Key Notes for Next Session
- **Seed**: Always use `SEED=42` for reproducibility
- **Golden files**: `experiments/*.json` are canonical artifacts - never commit verification output
- **Recovery**: If verification interrupted, use `SEED=42 python3 run_all_verification.py --restore-only`
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt`

## Verification Status
- `verify-quick`: 8 experiment drivers (E012, E023, E024, E027, E035, E037, E039, E042-lead)
- `verify-extended`: +18 more committed drivers
- `verify-full`: E042 n_sim=50 + 96-config sensitivity grid

## Important Guards
- `scripts/check_goldens_clean.py` - detects uncommitted changes to golden artifacts
- `scripts/check_golden_baseline.py` - compares against SHA-256 fingerprints in `ledger/golden_baseline.json`
- `scripts/check_data_coverage.py` - enforces cache coverage invariant

---
*This handoff was created automatically at session start. Update with specific task context before ending session.*