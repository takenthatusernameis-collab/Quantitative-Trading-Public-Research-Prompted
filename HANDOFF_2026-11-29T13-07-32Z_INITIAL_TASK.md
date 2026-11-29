# Agentic Work Session Handoff

## Timestamp
2026-11-29T14:07:12Z

## Working directory
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Current state
No active task assigned yet. This is the initial handoff marker for the next agentic work session.

## Suggested next task
The next agent should pick up from the board or run the local verification gate:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

If the user gives a specific task, execute it instead. Do not commit verification output; restore goldens via `SEED=42 python3 run_all_verification.py --restore-only` if a run is interrupted.

## Key conventions (from AGENTS.md)
- Always use `SEED=42`.
- `experiments/*.json` are canonical research artifacts — never commit verification output over them.
- Run `python3 -m py_compile` on changed Python files (no separate linter).
- Cache coverage is enforced; missing cache entries fail hard under `QUANT_RESEARCH_OFFLINE=1`.
- `cvxpy`/`cvxopt` optional; portfolio optimizer falls back to `scipy.optimize`.

## Board
Check `board_read()` for peer coordination messages before starting dependent work.
