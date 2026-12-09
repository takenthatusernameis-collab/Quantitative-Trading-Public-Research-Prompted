# Agentic Work Session Handoff — Initial Task

**Timestamp**: 2026-12-09T22:32:41Z
**Session ID**: Initial handoff created by user request (next session)
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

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

# Extended verification (~21 min; quick + 18 more committed drivers)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
#   or
make verify
```

## Critical Notes

- Never leave a verification run half-finished — it overwrites `experiments/*.json` and restores afterwards. Recover with `SEED=42 python3 run_all_verification.py --restore-only`.
- Golden baseline integrity: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement. Fix any mismatch before committing.
- Always use `SEED=42` for reproducibility.
- Cached parquet in `data/` (gitignored except pinned vintages). Cache coverage is an enforced invariant — `QUANT_RESEARCH_OFFLINE=1` makes missing caches fail hard.

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity.
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions.
3. Decide the next task: verification, analysis, or new experiment design.
4. Run in this order when changing code: `python3 -m py_compile` on changed files, then the relevant verification command.

## Initial Task

No specific task assigned yet — the next session should start with the integrity check above and then pull a task from the research ledger or user request.

---

*Durable handoff for agentic session continuity. Created 2026-12-09T22:32:41Z.*
