# Agentic Handoff — Initial Task

**Session time:** 2026-12-22T04:19:01Z
**Repo:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Task for next session

No explicit task was assigned in this session. Leave the repo clean and ready for the next agentic work session.

## Standing commands (from AGENTS.md)

Always run with `SEED=42`. Never commit verification output (`experiments/*.json`).

- `SEED=42 bash scripts/check.sh` — fast convention-robustness check (~seconds, offline)
- `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min, 8 drivers)
- `SEED=42 python3 run_all_verification.py --extended` — extended (~21 min, +18 drivers)
- `SEED=42 python3 run_all_verification.py --full` — full (~15 min, E042 n_sim=50 + grid)
- `SEED=42 python3 run_all_verification.py --restore-only` — recover goldens after interrupted run

## Critical invariants

- `experiments/*.json` are committed canonical goldens. Verification overwrites then restores them. Never leave a verification run half-finished; restore before committing.
- `QUANT_RESEARCH_OFFLINE=1` during suite runs; missing cache entries fail hard.
- Always use `SEED=42`.
- Add data inputs by committing the file then `python3 scripts/check_data_coverage.py --update`.
- Re-pin goldens only via `python3 scripts/check_golden_baseline.py --update` after a deliberate ledger-recorded change — never as a side effect of running verification.

## Lint / typecheck

Run `python3 -m py_compile` on any changed Python file. No separate linter configured.
