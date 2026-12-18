# Agentic Work Session Handoff

**Timestamp**: 2026-12-18T08:11:55Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
- **Fast check**: `SEED=42 bash scripts/check.sh` or `make check`
- **Quick verify** (~8 min): `SEED=42 python3 run_all_verification.py` or `make verify-quick`
- **Extended verify** (~21 min): `SEED=42 python3 run_all_verification.py --extended` or `make verify-extended`
- **Full verify** (~15 min): `SEED=42 python3 run_all_verification.py --full` or `make verify-full`

## Key Integrity Notes
- `experiments/*.json` are canonical research artifacts — verification overwrites and restores them
- Never leave a verification run half-finished; use `--restore-only` to recover
- Golden baseline pinned in `ledger/golden_baseline.json` — do not re-pin without ledger entry
- Data cache coverage enforced via `scripts/check_data_coverage.py` and `ledger/data_baseline.json`

## Current State
No active verification run detected. Ready for next task.