# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T14:13:19Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Key Integrity Notes

- `experiments/*.json` are canonical research artifacts — verification suite backs them up and restores after
- Never leave a verification run half-finished; use `--restore-only` to recover if interrupted
- Golden baseline pinned in `ledger/golden_baseline.json` — never re-pin without ledger entry
- Cache coverage enforced via `scripts/check_data_coverage.py` and `ledger/data_baseline.json`

## Next Session Starting Point

Run `SEED=42 bash scripts/check.sh` to verify environment integrity before any work.