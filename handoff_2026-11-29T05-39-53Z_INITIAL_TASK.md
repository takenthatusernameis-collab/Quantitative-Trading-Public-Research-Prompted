# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T12:10:41Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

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

## Key Notes
- Always use `SEED=42` for reproducibility
- Golden files in `experiments/*.json` are canonical artifacts
- Verification suite backs up goldens before re-running and restores them afterward
- Never commit verification output; restore with `--restore-only` if interrupted
- Cache coverage is enforced invariant (ledger E048)
- Optimizer determinism fixed via E050 exact active-set enumeration (ledger E049/E050)

## Next Session Starting Point
Ready to run verification suite or continue research from ledger/RESEARCH_LEDGER.md