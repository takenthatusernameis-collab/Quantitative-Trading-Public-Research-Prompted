# Agentic Work Session Handoff

**Timestamp**: 2026-12-05T06:33:10Z
**Session**: Initial task message for next agentic work session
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

## Key Files
- `AGENTS.md` - Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` - Validated strategies documentation
- `experiments/*.json` - Canonical research artifacts (golden files)
- `scripts/check.sh` - Convention robustness check
- `run_all_verification.py` - Main verification suite

## Important Notes
- Always use `SEED=42` for reproducibility
- Golden files in `experiments/` are committed artifacts - verification backs them up and restores them
- Never commit verification output; restore with `--restore-only` if interrupted
- Data cached in `data/` (gitignored except pinned vintages)

## Next Steps
The next agent should review `AGENTS.md` for full project conventions and run `SEED=42 bash scripts/check.sh` to verify the environment is working correctly.