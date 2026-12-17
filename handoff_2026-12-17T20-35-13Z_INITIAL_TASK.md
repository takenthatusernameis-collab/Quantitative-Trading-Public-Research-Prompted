# Agentic Work Session Handoff

**Timestamp:** 2026-12-17T23:00:43Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Overview

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

---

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

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
#   or
make verify

# Skip slow batch/regression steps (convention only)
SEED=42 python3 run_all_verification.py --skip-slow

# Recover the golden artifacts after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

---

## Critical Integrity Notes

1. **Golden files** in `experiments/*.json` are canonical artifacts. Verification overwrites them temporarily and restores after.
2. **Never leave a verification run half-finished** - use `--restore-only` or `git checkout -- experiments/` to recover.
3. **Golden baseline** is pinned in `ledger/golden_baseline.json` (SHA-256 fingerprints). Re-pinning requires deliberate action via `scripts/check_golden_baseline.py --update`.
4. **Data cache coverage** is enforced - all inputs must be pinned in `ledger/data_baseline.json`.
5. **Seed**: Always use `SEED=42` for reproducibility.

---

## Recent Context (Ledger Entries)

- **E049**: Optimizer determinism fix - SLSQP status gating removed, validation now on constraints only
- **E050**: Exact KKT active-set enumeration as primary tangency solver - made E041/E042 bit-reproducible
- **E048**: E030 panel pinned (16-ETF input committed), E029 fundamentals pinned offline
- **E045**: E029 offline-reproducible since 2026-10-20

---

## Next Session Starting Point

Run `SEED=42 bash scripts/check.sh` to verify environment integrity before any work.

---

*This handoff was created automatically at session end. Update as needed for the next session.*