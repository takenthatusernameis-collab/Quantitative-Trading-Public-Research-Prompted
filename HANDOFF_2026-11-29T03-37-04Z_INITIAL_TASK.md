# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T03:41:51Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

## Key Files
- `ledger/RESEARCH_LEDGER.md` - Documented surviving validated strategies
- `experiments/*.json` - Canonical research artifacts (golden files)
- `scripts/check.sh` - Convention robustness check
- `run_all_verification.py` - Main verification suite
- `AGENTS.md` - Project commands & conventions

## Important Notes
- Golden files in `experiments/` are committed artifacts - verification backs them up and restores after re-running
- Never commit verification output; restore with `run_all_verification.py --restore-only` if interrupted
- Seed is always `SEED=42` for reproducibility
- Data cached in `data/` (gitignored except pinned vintages)
- Dependencies: `pip install -r requirements.txt`