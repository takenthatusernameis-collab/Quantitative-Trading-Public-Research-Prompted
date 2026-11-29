# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T05:43:39Z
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
```

## Key Files
- `ledger/RESEARCH_LEDGER.md` — Documented surviving strategies
- `experiments/*.json` — Canonical research artifacts (golden files)
- `data/vintages.json` — Pinned data cache vintages
- `ledger/golden_baseline.json` — SHA-256 fingerprints of golden artifacts
- `ledger/data_baseline.json` — SHA-256 fingerprints of data cache

## Important Notes
- Always use `SEED=42` for reproducibility
- Golden files in `experiments/` are committed artifacts — never commit verification output
- If verification interrupted: `SEED=42 python3 run_all_verification.py --restore-only`
- Cache coverage is enforced invariant (see `scripts/check_data_coverage.py`)
- Optimizer determinism fixed via exact KKT active-set enumeration (ledger E050)

## Next Session Starting Point
No specific task assigned. Awaiting user direction for next research/verification task.
