# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T04:35:48Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Initial Task
No outstanding task assigned. Repository is at the verified baseline; research phase complete (E001–E043). Next session should run `SEED=42 bash scripts/check.sh` to confirm golden integrity before any work.

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py
SEED=42 python3 run_all_verification.py --extended
SEED=42 python3 run_all_verification.py --full
```

## Key Files
- `ledger/RESEARCH_LEDGER.md`
- `experiments/*.json`
- `scripts/check.sh`
- `run_all_verification.py`
- `AGENTS.md`

## Important Notes
- Golden files in `experiments/` are committed artifacts
- Never commit verification output
- Seed is always `SEED=42`
- Data cached in `data/`
- Dependencies: `pip install -r requirements.txt`
