# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T23:01:20Z
**Session ID**: Initial handoff for next session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research repository on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043)**. Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Current State

- All experiments (E001-E043) are complete
- Verification suite is fully operational
- Golden baselines are pinned in `ledger/golden_baseline.json`
- Data cache coverage is enforced via `scripts/check_data_coverage.py`
- Portfolio optimizer uses exact KKT active-set enumeration (E050 fix)

## Next Steps for New Session

1. Run `make check` to verify baseline integrity
2. Run `make verify-quick` for quick verification
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Review any open issues or planned experiments

## Important Notes

- **Never leave a verification run half-finished** - it overwrites `experiments/*.json` and restores them afterward
- Use `SEED=42` for all runs (walk-forward + placebo RNG)
- If interrupted, recover with `python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Golden files are committed artifacts - do not commit verification output
- The CI gate template is at `.github/workflow-templates/verification-gate.yml` (maintainer must create actual workflow)

## Files to Review

- `AGENTS.md` - Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` - Validated strategies
- `ledger/golden_baseline.json` - Pinned SHA-256 fingerprints
- `scripts/check.sh` - Convention robustness check
- `run_all_verification.py` - Main verification suite