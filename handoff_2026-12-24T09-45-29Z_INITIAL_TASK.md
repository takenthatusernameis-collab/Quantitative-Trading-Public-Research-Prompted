# Agentic Work Session Handoff

**Timestamp**: 2026-12-24T09:45:29Z
**Session ID**: Initial session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min; 8 drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 committed drivers)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

## Key Files
- `ledger/RESEARCH_LEDGER.md` - Documented surviving strategies
- `experiments/*.json` - Canonical research artifacts (golden files)
- `scripts/check.sh` - Convention robustness check
- `run_all_verification.py` - Main verification suite
- `AGENTS.md` - Project commands & conventions

## Verification State
- Golden files in `experiments/` are canonical baselines — never commit verification output
- Verification suite backs up goldens before re-running and restores afterwards
- Never leave a verification run half-finished (`.verify_snapshot/` recovery; `check_goldens_clean.py` fails on stale snapshot)
- If interrupted: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`)
- Cache coverage enforced via `scripts/check_data_coverage.py`; run with `QUANT_RESEARCH_OFFLINE=1`
- `scripts/check_golden_baseline.py` guards committed goldens against re-pinning
- `py_compile` on changed Python files (no separate linter configured)

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment / conventions
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Use `make verify-quick` / `make verify` for fast validation
4. Refer to `AGENTS.md` for full command reference
5. Do not leave a verification run half-finished; restore before committing
6. `SEED=42` always; walk-forward + placebo RNG

## Durable Handoff Note
This is the initial task message for the next agentic work session. If no further task is specified, report completion and stop — do not continue in pointless back-and-forth.
