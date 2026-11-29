# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-29T02:52:14Z
**Workspace:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Git repo:** yes (clean working tree assumed)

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

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py

# Skip slow batch/regression steps
SEED=42 python3 run_all_verification.py --skip-slow

# Recover golden artifacts after interrupted verification
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Integrity Notes
- `experiments/*.json` are canonical research artifacts — verification overwrites and restores them
- Backup lives in `.verify_snapshot/` with `ACTIVE.json` marker (gitignored)
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against baseline drift
- If `check.sh` reports golden mismatch, fix **before** committing
- Never re-pin artifacts to silence tolerance violations — only deliberate code changes with ledger entry

## Reproducibility
- **Seed:** Always `SEED=42`
- **Data:** Cached parquet in `data/` (pinned vintages 2026-10-12 and 2026-10-11)
- **E029 fundamentals:** Pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- **Cache coverage:** Enforced invariant via `scripts/check_data_coverage.py`

## Active Items / Next Steps
- No active verification run (snapshot clean)
- Ledger documents surviving strategies; all experiments pre-registered with falsification expectations
- CI gate template at `.github/workflow-templates/verification-gate.yml` (maintainer must create via GitHub UI)

---
*Generated automatically for session continuity*