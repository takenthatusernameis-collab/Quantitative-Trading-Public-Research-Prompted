# Durable Handoff — Initial Task for Next Agentic Work Session

**Created (UTC):** 2026-12-02T11:47:29Z
**Repo:** Quantitative-Trading-Public-Research-Prompted
**Branch:** main
**HEAD:** a9fff784 chore(kilo): checkpoint agent session
**Working tree:** `experiments/` clean (goldens match HEAD); only ignored `src/__pycache__/cache_keys.cpython-312.pyc` bytecode noise shows as modified.
**Verify snapshot/reports:** absent (no interrupted or live run; nothing to recover).

## Project status

Research phase complete (E001–E043). Surviving validated strategies are recorded in `ledger/RESEARCH_LEDGER.md`. No new strategy family is warranted; do not introduce new strategies or move goalposts. Closed — do not reopen: E049/E050 optimizer determinism and E041/E042 ill-conditioned-QP residual drift. Do not re-pin E041/E042 to silence drift; there is no remaining tolerance violation.

## Initial task for the next session

No specific user task was defined in this session. On start, do the following in order:

1. Confirm environment integrity (offline, ~seconds):
   ```bash
   SEED=42 bash scripts/check.sh      # or: make check
   ```
2. Read `ledger/RESEARCH_LEDGER.md` for current strategy status and any open items.
3. Check the shared board and `git log --oneline -10` for the latest intent before doing any new work.
4. If resuming verification, never leave it half-finished:
   ```bash
   SEED=42 python3 run_all_verification.py            # quick (~8 min)
   SEED=42 python3 run_all_verification.py --extended # ~21 min
   SEED=42 python3 run_all_verification.py --full     # ~15 min
   SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
   ```

## Hard rules (from AGENTS.md)

- Always use `SEED=42`.
- `experiments/*.json` are the canonical golden artifacts. Verification backs them up and restores them; **never commit verification output**. If a run is interrupted, restore with `--restore-only` (or `git checkout <last-good-commit> -- experiments/<file>`).
- Never re-pin goldens to silence a tolerance failure; re-pin only for a deliberate, ledger-recorded change (`python3 scripts/check_golden_baseline.py --update`).
- Offline data coverage is enforced (`QUANT_RESEARCH_OFFLINE=1`); all inputs must be committed and SHA-256 pinned in `ledger/data_baseline.json`.
- Do not create `.github/workflows/` CI gates or commit unless the user explicitly asks.

## Notes

- This file is the durable handoff; the `handoff_CURRENT` / `handoff_LATEST` / `next` aliases point here. Prior handoffs are retained for history.
- If you complete work, leave a new timestamped `handoff_<UTC>_INITIAL_TASK.md` and repoint the aliases so the next session can find it.
- Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.

---
*Durable handoff created at session start for the next agentic work session.*
