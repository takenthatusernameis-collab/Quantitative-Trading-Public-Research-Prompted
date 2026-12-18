# Agentic Work Session Handoff

**Timestamp**: 2026-12-18T15:11:22Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Current State
- No active experiment runs in progress
- All verification commands available via `make check`, `make verify`, `make verify-quick`, `make verify-extended`, `make verify-full`
- Golden artifacts in `experiments/*.json` are the canonical research artifacts
- Data cached in `data/` (gitignored except pinned vintages)

## Key Commands for Next Session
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

## Important Notes
- **Seed**: Always use `SEED=42` for reproducibility
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Do not commit verification output**: If a run is interrupted, restore with `run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Cache coverage**: Enforced invariant - all data inputs must be pinned in `ledger/data_baseline.json`
- **Optimizer determinicity**: Portfolio optimizer validates on constraints, not solver exit status (ledger E049/E050)

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current experiment dispositions
3. Review any open issues or planned experiments
4. Consider running verification suite if making changes

---
*This handoff was created automatically at session start. Update as needed during work.*