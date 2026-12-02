# Agentic Work Session Handoff

**Timestamp:** 2026-12-02T12:52:23Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Workspace Root:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is the **Quantitative-Trading-Public-Research-Prompted** repository - an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data.

**Research Phase:** Complete (E001–E043)
**Surviving Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`

## Quick Start Commands (for next session)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
# or
make verify
```

## Important Notes for Next Session

1. **Baseline Integrity:** `experiments/*.json` are canonical research artifacts. Verification suite overwrites them during re-runs and restores afterward. **Never leave a verification run half-finished.**

2. **Recovery:** If interrupted, use `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

3. **Golden Baseline:** `ledger/golden_baseline.json` pins SHA-256 fingerprints. Never re-pin as side effect of verification.

4. **Reproducibility:** Always use `SEED=42`. Data cached in `data/` (gitignored except pinned vintages).

5. **CI Gate:** Cannot be created by automated agents - maintainer must create via GitHub UI using template at `.github/workflow-templates/verification-gate.yml`

## Key Files to Review

- `AGENTS.md` - Project commands & conventions (this file's instructions)
- `ledger/RESEARCH_LEDGER.md` - Surviving validated strategies
- `ledger/golden_baseline.json` - SHA-256 pinned artifacts
- `data/vintages.json` - Pinned data vintage (2026-10-12)
- `data/fundamentals_vintages.json` - E029 fundamentals snapshot
- `scripts/check.sh` - Fast convention check script
- `run_all_verification.py` - Main verification suite

## Current State

No active verification run in progress. Working tree clean relative to HEAD (verify with `scripts/check_goldens_clean.py`).