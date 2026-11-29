# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T13:12:34Z
**Session**: Initial task message for next agentic work session

## Project State
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- Golden artifacts in `experiments/*.json` are canonical baselines
- Verification suite: `run_all_verification.py` with quick/extended/full modes

## Immediate Next Steps (if any)
- No active verification run in progress (snapshot clean)
- All experiment drivers committed and reproducible with SEED=42
- Convention robustness check passes (`scripts/check.sh`)

## Key Commands for Next Session
```bash
# Fast convention check
SEED=42 bash scripts/check.sh

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min + E042 n_sim=50)
SEED=42 python3 run_all_verification.py --full
```

## Important Notes
- Golden artifacts in `experiments/` are restored after each verification run
- Never commit verification output — use `--restore-only` if interrupted
- Data cache in `data/` (pinned vintages 2026-10-11, 2026-10-12)
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- E030 16-ETF panel now committed (offline-reproducible since 2026-10-20)
- Optimizer uses exact KKT active-set enumeration (E050 fix, bit-reproducible)

---
*This handoff is durable across sessions. Update with new task context when starting work.*