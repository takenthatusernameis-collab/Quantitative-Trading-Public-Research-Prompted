# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T02:48:26Z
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
- Baseline integrity: `experiments/*.json` are canonical artifacts; verification overwrites and restores them
- Seed must always be `SEED=42` for reproducibility
- Data cached in `data/` (gitignored except pinned vintages)
- Cache coverage is enforced invariant (ledger E048)
- Optimizer determinism fixed via exact KKT active-set enumeration (ledger E049/E050)

## Last Known State
- Verification suite passes (all 18 extended drivers reproduce with 0 differences as of 2026-11-23)
- No open issues or blockers
- Ready for next research phase or verification run