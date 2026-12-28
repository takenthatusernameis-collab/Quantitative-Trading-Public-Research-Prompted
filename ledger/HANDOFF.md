# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-28T22-28-57Z
**HEAD:** `419f1337` (`chore(kilo): checkpoint agent session`), == `origin/main` (0 ahead / 0 behind)
**Branch:** `main`
**Working tree:** dirty only by an unstaged `src/__pycache__/cache_keys.cpython-312.pyc` bytecode change plus this new timestamped file, the `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies, and repointed generic aliases. No live verification (`.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent).
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` before any driver or verification run.

This file supersedes `handoff_2026-12-28T22-28-18Z_INITIAL_TASK.md` (and the `ledger/HANDOFF.md` / `kilo_handoff.md` mirrors of that content). The newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff:

1. Confirm `git status --short --branch` and the three guards below still pass (they passed at this handoff's timestamp).
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## Loop control — avoid a refresh spiral

This is a handoff-only refresh written because a new explicit handoff request arrived. Do not refresh again merely because a prior handoff exists; create one only when a new substantive task arrives or at the end of substantive work, and only if requested. When writing, repoint generic aliases and sync mirrors (below), but do not revert them to force a clean tree; committing handoff files is optional and only if explicitly requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff:
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD; check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
   - Provision dependencies first: system Python 3.12.3 has **no numpy**; use an isolated venv or `pip install -r requirements.txt`.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min quick), `--extended` (~21 min, 26 drivers), or `--full` (~15 min, E042 n_sim=50 + 96-config grid). Recover with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing grid gates needs a dedicated pre-registered confirmatory run with a full placebo before promotion.

## Baseline verified at handoff time (2026-12-28T22-28Z)

- HEAD `419f1337` == `origin/main`; working tree clean before this handoff (only pre-existing unstaged pycache bytecode change).
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- `data/panel.parquet` absent/untracked (carried forward); do not treat as missing tracked input.
- Guards passed verbatim:
  - `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
