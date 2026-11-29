# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T12:04:53Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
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

## Key Artifacts
- **Golden files**: `experiments/*.json` (committed artifacts, never modified by verification)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (surviving validated strategies)
- **Data cache**: `data/` (gitignored except pinned vintages)
- **Verification snapshot**: `.verify_snapshot/` (gitignored, for recovery)

## Critical Rules
1. **Never leave verification half-finished** - golden files are backed up and restored; interrupted runs must be recovered with `--restore-only`
2. **Seed always 42** - walk-forward + placebo RNG
3. **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
4. **Cache coverage enforced** - `scripts/check_data_coverage.py` validates all data inputs
5. **Do not commit verification output** - restore goldens before committing

## Next Steps for New Session
- Run `SEED=42 bash scripts/check.sh` to verify environment integrity
- Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
- Check `git status` for any uncommitted changes before starting work