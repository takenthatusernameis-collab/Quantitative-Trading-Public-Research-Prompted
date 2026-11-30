# Agent Handoff — 2026-11-30T06:32:19Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git HEAD**: `b3e0b84a` (branch `main`) — `chore(kilo): checkpoint agent session`
- **Git Status**: Clean except modified `__pycache__/*.pyc` (build artifacts, safe to ignore)
- **Verify snapshot**: none present (`.verify_snapshot/` absent) — no verification run in progress
- **Environment check**: `SEED=42 bash scripts/check.sh` → **ALL CHECKS PASSED** (prior session, 2026-11-30T06:31Z). Re-confirm before deeper work.

## Initial Task for Next Session
**Confirm the environment is healthy before any deeper work:**

```bash
SEED=42 bash scripts/check.sh
```

Expected: `=== All checks passed ===`. If it reports a golden mismatch, fix it before committing — a checkpoint commit that captures verification output silently replaces the canonical baseline.

## Key Commands for Next Session
```bash
# Fast convention check (offline, seconds)
SEED=42 bash scripts/check.sh

# Quick verification (~8 min; 8 drivers in the 5a block)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 committed drivers vs golden)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py

# Recover goldens after an interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Critical Integrity Notes
- **Never leave verification half-finished**: `run_all_verification.py` backs up `experiments/*.json` to `.verify_snapshot/` (with an `ACTIVE.json` pid marker) and restores afterward. If killed (SIGKILL/OOM/timeout), recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- **Golden baseline protection**: `scripts/check_goldens_clean.py` (working tree vs HEAD) and `scripts/check_golden_baseline.py` (vs SHA-256 pinned in `ledger/golden_baseline.json`) guard against accidental baseline replacement. Run `scripts/check.sh` before committing; never re-pin as a side effect of verification.
- **Offline reproducibility**: `QUANT_RESEARCH_OFFLINE=1` enforced in verification. Cache coverage validated by `scripts/check_data_coverage.py` against `ledger/data_baseline.json`.
- **Do not commit verification output**: if a run is interrupted, the working tree holds driver output instead of goldens — restore before committing.

## Current State
- Research phase complete (E001–E043); all experiments have pre-registered falsification expectations.
- Verified strategies documented in `ledger/RESEARCH_LEDGER.md`.
- No active verification run; snapshot clean; `check.sh` green as of 2026-11-30T06:31Z.

## Next Steps (if continuing)
1. Run `SEED=42 bash scripts/check.sh` to verify environment.
2. Choose verification tier based on time budget (quick / extended / full).
3. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies.
4. Consider promoting PARTIAL results (E042) with a dedicated pre-registered confirmatory run.
