# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T04:32:48Z
**Session ID**: Initial handoff created for next agentic work session

## Project Context
Quantitative Trading Research Repository - Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data.

## Current State
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- All experiments pre-registered with falsification expectations and promotion gates

## Quick Commands for Next Session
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

## Key Files
- `AGENTS.md` - Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` - Validated strategies
- `experiments/*.json` - Canonical research artifacts (golden files)
- `data/vintages.json` - Pinned data vintage (2026-10-12)
- `data/fundamentals_vintages.json` - E029 fundamentals snapshot

## Important Notes
- Always use `SEED=42` for reproducibility
- Golden files in `experiments/` are committed artifacts - verification overwrites and restores them
- Never commit verification output - restore with `--restore-only` if interrupted
- Cache coverage is enforced invariant - missing cache entries fail hard in offline mode