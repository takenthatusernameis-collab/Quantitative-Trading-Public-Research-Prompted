# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-28T22-36-04Z
**HEAD:** `e0e6f3ea` (`chore(kilo): checkpoint agent session`), == `origin/main` (0 ahead / 0 behind)
**Branch:** `main`
**Working tree:** clean at baseline except a deleted untracked `src/__pycache__` pycache; after writing this handoff it is dirty only by the new timestamped file, the `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies, and repointed generic aliases. No live verification (`.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent).
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` before any driver or verification run.

This file supersedes `handoff_2026-12-28T22-34-57Z_INITIAL_TASK.md`. The newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff:

1. Confirm `git status --short --branch` and the three guards below still pass.
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff.
3. Baseline check before any dependent work:
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
   - Provision dependencies first: system Python 3.12.3 has **no numpy**; use an isolated venv or `pip install -r requirements.txt`.
4. Only on explicit user request: run verification via `SEED=42 python3 run_all_verification.py` (quick ~8 min), `--extended` (~21 min), or `--full` (~15 min). Recover with `--restore-only` if interrupted.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`.

## Baseline verified at handoff time (2026-12-28T22-36Z)

- HEAD `e0e6f3ea` == `origin/main`; working tree clean before this handoff (aside from deleted untracked pycache).
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- Guards passed verbatim:
  - `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. Note: `check.sh` needs the dependency stack; system Python lacks numpy, so provision it first.

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                 # fast (~seconds)
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min
SEED=42 python3 run_all_verification.py --full      # ~15 min
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

## Key Invariants

1. Never leave verification half-finished.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification.
6. CI: `.github/workflows/verification-gate.yml` cannot be created by agents.
7. Security: never commit secrets/keys.
8. Durability: timestamped file at repo root + `ledger/HANDOFF.md` and `kilo_handoff.md` mirrors + repointed generic aliases.

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request.

(End of file)
