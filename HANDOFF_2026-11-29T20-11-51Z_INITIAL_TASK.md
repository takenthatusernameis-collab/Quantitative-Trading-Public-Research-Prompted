# Durable Handoff — Initial Task for Next Session

**Timestamp:** 2026-11-29T20:11:51Z
**Session:** Kilo (kilo-auto/free)

## Context

Repository: Quantitative-Trading-Public-Research-Prompted
Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
Baseline artifacts: `experiments/*.json` are committed goldens; verification suite backs them up before re-running and restores afterwards. Never leave a verification run half-finished.

See `AGENTS.md` for full commands/conventions:
- `SEED=42 bash scripts/check.sh` — convention-robustness check + template validation (fast, offline)
- `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min)
- `SEED=42 python3 run_all_verification.py --restore-only` — recover goldens after interrupted run

## Recommended Initial Task

Run the fast convention check to confirm baseline integrity:

```
SEED=42 bash scripts/check.sh
```

If it passes, proceed to quick full verification:

```
SEED=42 python3 run_all_verification.py
```

Verify `experiments/` goldens are restored after any run (use `--restore-only` if interrupted).

## Constraints / Notes

- Always use `SEED=42`.
- Never commit verification output or overwrite `experiments/*.json` goldens as a side effect.
- Re-pinning requires `python3 scripts/check_golden_baseline.py --update` and must be recorded in the ledger.
- Data inputs are pinned in `ledger/data_baseline.json`; missing cache entries fail hard under `QUANT_RESEARCH_OFFLINE=1`.
- `cvxpy`/`cvxopt` optional; optimizer falls back to scipy.
- Dependencies are NOT installed in this environment (`import numpy` fails); run `python3 -m pip install -r requirements.txt` first.
- HEAD carries a contaminated golden baseline: 5 of 107 pinned artifacts differ from `ledger/golden_baseline.json` (pure float drift). Recover from commit `c5038332` — do NOT re-pin. See prior handoff `HANDOFF_2026-11-29T14-11-59Z_INITIAL_TASK.md` for the full surgical recovery procedure.

*This handoff was created for the next agentic work session at 2026-11-29T20:11:51Z.*
