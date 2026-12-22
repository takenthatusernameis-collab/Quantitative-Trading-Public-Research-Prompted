# Handoff — Initial Task

**Timestamp:** 2026-12-22T23:27:19Z
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Context

This is a quantitative-strategy research repo (US equities, futures, macro, 2014–2026). Research phase E001–E043 is complete; surviving strategies are in `ledger/RESEARCH_LEDGER.md`.

Canonical research artifacts live in `experiments/*.json` and must not be modified by verification runs. Verification backs up and restores them.

## Key commands (see AGENTS.md)

- `SEED=42 bash scripts/check.sh` — convention-robustness check + template validation (seconds, offline)
- `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min)
- `SEED=42 python3 run_all_verification.py --extended` — extended verification (~21 min)
- `SEED=42 python3 run_all_verification.py --full` — full verification (~15 min)
- `SEED=42 python3 run_all_verification.py --skip-slow` — skip slow batch/regression steps
- `SEED=42 python3 run_all_verification.py --restore-only` — recover golden artifacts after an interrupted run
- `SEED=42 python3 scripts/check_data_coverage.py --update` — re-pin a new data input
- `python3 scripts/check_golden_baseline.py --update` — re-pin a changed artifact (must be recorded in ledger first)

## Next session initial task

No specific task was assigned in this session. The next agentic work session should:

1. Check `git status` and `git log --oneline -10` to confirm the working tree is clean.
2. Confirm `experiments/` matches HEAD (no captured verification output left behind): run `SEED=42 bash scripts/check.sh`.
3. If a verification run was interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` before committing anything.
4. Pick up the next experiment driver from `experiments/` or `ledger/RESEARCH_LEDGER.md` and follow the pre-registration convention (`pre_registered` JSON block + docstring with gates, falsification expectations, sensitivity grid).

## Notes

- Always use `SEED=42` for reproducibility.
- Never commit verification output; restore goldens before committing.
- Do not commit `experiments/*.json` changes as a side effect of running the suite.
- `QUANT_RESEARCH_OFFLINE=1` is used by the suite; missing cache entries fail hard.
