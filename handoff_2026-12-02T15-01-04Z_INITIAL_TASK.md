# Handoff — Agentic Work Session

**Timestamp:** 2026-12-02T16:00:44Z
**Session ID:** (current session)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

---

## Quick Reference Commands

| Command | Purpose |
|---------|---------|
| `SEED=42 bash scripts/check.sh` | Fast convention-robustness check + template validation (~seconds, offline) |
| `SEED=42 python3 run_all_verification.py` | Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2) |
| `SEED=42 python3 run_all_verification.py --extended` | Extended verification (~21 min; quick + 18 more committed drivers, structural match) |
| `SEED=42 python3 run_all_verification.py --full` | Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid) |
| `SEED=42 python3 verify_convention_robustness.py` | Convention robustness only (reads JSONs, no writes) |
| `SEED=42 python3 run_all_verification.py --skip-slow` | Skip slow batch/regression steps (convention only) |
| `SEED=42 python3 run_all_verification.py --restore-only` | Recover golden artifacts after interrupted verification |

---

## Key Integrity Rules (from AGENTS.md)

1. **Golden files** (`experiments/*.json`) are canonical artifacts. Verification overwrites them temporarily and restores them afterward.
2. **Never leave verification half-finished** — a run that is killed stays recoverable via `.verify_snapshot/` with `ACTIVE.json` marker.
3. **Recovery:** `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
4. **Cache coverage is an enforced invariant** — `scripts/check_data_coverage.py` validates all data.download() call sites.
5. **Do not commit verification output** — restore before committing.

---

## Current State

- Research phase complete (E001–E043)
- Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`
- All verification commands use `SEED=42` for reproducibility
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

---

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Run `SEED=42 python3 run_all_verification.py` for quick verification
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Review any open issues or planned experiments in the ledger

---

*This handoff was created automatically at session start. Update as needed.*