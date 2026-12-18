# Agentic Work Session Handoff

**Timestamp**: 2026-12-18T01:56:29Z
**Session ID**: Initial session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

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

## Key Files
- `ledger/RESEARCH_LEDGER.md` - Documented surviving strategies
- `experiments/*.json` - Canonical research artifacts (golden files)
- `scripts/check.sh` - Convention robustness check
- `run_all_verification.py` - Main verification suite
- `AGENTS.md` - Project commands & conventions

## Verification State
- Golden files in `experiments/` are canonical baselines
- Verification suite backs up goldens before re-running, restores after
- Never commit verification output; restore with `--restore-only` if interrupted
- Cache coverage enforced via `scripts/check_data_coverage.py`
- `scripts/check_golden_baseline.py` guards committed goldens against re-pinning

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Use `make verify-quick` for fast validation
4. Refer to `AGENTS.md` for full command reference
5. Do not leave a verification run half-finished (`.verify_snapshot/` recovery)
