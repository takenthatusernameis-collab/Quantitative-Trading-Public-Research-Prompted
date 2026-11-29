# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T22:16:20Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `ddf3c0f004987f6f2c3cdee7c54c3824551917c0`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T22:16:20Z)

- Git tree clean aside from ignored `src/__pycache__` bytecode noise; no pending verification run (`.verify_snapshot/`, `.verify_reports/` absent).
- **Blocking env gap:** `numpy`/`pandas` not importable; install via `pip install -r requirements.txt` before running any driver or verification suite.
- Research phase complete (E001–E043); baselines pinned: 107 golden artifacts, 35 data inputs.
- Closed items (do not reopen): E049/E050, E041/E042 ill-conditioned-QP drift; do not re-pin artifacts.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, or modify goldens/baselines without direction.

**Real work (fix state, then stop):**

1. `pip install -r requirements.txt` (numpy/pandas missing — sole blocker).
2. Confirm no live verification run (`.verify_snapshot/` absent; recover with `--restore-only` only if a live `ACTIVE.json` owner exists).
3. `SEED=42 python3 scripts/check_golden_baseline.py` → expect all 107 pinned artifacts match.
4. `SEED=42 python3 scripts/check_data_coverage.py` (35 pinned inputs present/tracked/unchanged).
5. `SEED=42 bash scripts/check.sh` (fast, offline) — only after deps installed.
6. Report status and await direction.

**Do not** re-pin artifacts, overwrite goldens, or commit unless explicitly asked.

## Guardrails

- Never commit driver verification output over canonical goldens.
- Never re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json` without explicit re-baseline instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent.
- Do not change pre-registered gates, sensitivity grids, or outcomes without justification + ledger update.
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention (overnight reported alongside).

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Handoff Provenance

- **Supersedes:** `handoff_2026-11-29T22-15-40Z_INITIAL_TASK.md` and earlier same-day handoffs.
- **Durable copy:** this file in repo root.
- **Note:** concurrent sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this timestamped file is the durable record.

(End of file)
