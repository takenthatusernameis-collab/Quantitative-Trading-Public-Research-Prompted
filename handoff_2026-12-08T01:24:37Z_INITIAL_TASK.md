# Agentic Work Session Handoff — Initial Task

**Timestamp**: 2026-12-08T01:24:37Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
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

## Key Notes
- **Seed**: Always use `SEED=42` for reproducibility
- **Golden files**: `experiments/*.json` are canonical artifacts — never commit verification output
- **Recovery**: If verification interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`)
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Dependencies**: `pip install -r requirements.txt`
- **Convention**: Close-to-close is the v1.2.3 primary convention; overnight decomposition reported alongside

## Last Verification Status
Run `scripts/check.sh` to verify current state before proceeding.

## Initial Task for Next Session
Review the open handoff items in `HANDOFF-2026-12-08T01:22:21Z.md`, run `SEED=42 bash scripts/check.sh` to confirm the baseline is clean, then continue research work per the pre-registered experiment gates in `ledger/RESEARCH_LEDGER.md`.