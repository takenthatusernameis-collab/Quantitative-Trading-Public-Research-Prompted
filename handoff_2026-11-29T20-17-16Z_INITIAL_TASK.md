# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T23:14:05Z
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

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Key Artifacts
- **Golden files**: `experiments/*.json` (committed canonical artifacts)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (surviving validated strategies)
- **Data cache**: `data/` (gitignored except pinned vintages)
- **Verification reports**: `.verify_reports/` (gitignored)

## Baseline Integrity Rules
- `experiments/*.json` are canonical — verification overwrites and restores them
- Never leave a verification run half-finished
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only`
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard integrity

## Reproducibility
- **Seed**: Always use `SEED=42`
- **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- **Dependencies**: `pip install -r requirements.txt`

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Use `make verify-quick` for fast validation
4. Review any open issues in the ledger before new experiments

## Notes
- No CI workflow can be created by agents (maintainer must do via GitHub UI)
- Template at `.github/workflow-templates/verification-gate.yml`
- Lint: `python3 -m py_compile` on changed files