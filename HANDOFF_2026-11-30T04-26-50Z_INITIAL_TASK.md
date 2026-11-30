# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T04:26:50Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — see `git rev-parse HEAD`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-30T04:26:50Z)

- Research phase complete (**E001–E043**). Surviving validated strategies and dispositions are in `ledger/RESEARCH_LEDGER.md`.
- No new user task assigned. Default action for next session: wait for explicit user instructions.
- Do not reopen closed E049/E050 (optimizer determinism / exact KKT active-set enumeration) or E041/E042 residual ill-conditioned-QP drift; do not re-pin E041/E042 artifacts.
- Environment gap to be aware of: `numpy`/`pandas` may not be importable in this runner; install via `pip install -r requirements.txt` before running drivers.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

If a verification/baseline check is requested, run in order:
1. `pip install -r requirements.txt` (if numpy/pandas missing)
2. Confirm `.verify_snapshot/` absent; if a live owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only` (do not delete a live snapshot).
3. `SEED=42 python3 scripts/check_golden_baseline.py`
4. `SEED=42 python3 scripts/check_data_coverage.py`
5. `SEED=42 bash scripts/check.sh`
6. Report status and await direction.

Do not re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Guardrails

- Never commit driver verification output over canonical goldens.
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent.
- Do not change pre-registered gates, sensitivity grids, or outcomes without explicit justification and a ledger update.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation time):** `HANDOFF_2026-11-30T00-20-00Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions write handoffs; this timestamped file is the durable record.

(End of file)
