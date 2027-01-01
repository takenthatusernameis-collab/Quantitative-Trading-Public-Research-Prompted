# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2027-01-01T04-03-11Z
**HEAD:** `d7ee2618` (`chore(kilo): checkpoint agent session`, 2027-01-01T04:02:30Z), == `origin/main` (0 ahead / 0 behind via `git rev-list --left-right --count origin/main...HEAD`)
**Branch:** `main`
**Working tree:** clean before this handoff; after writing it, only this new timestamped handoff file (untracked), `ledger/HANDOFF.md` (modified mirror), and repointed generic alias symlinks differ. No `experiments/`, `src/`, `scripts/`, or tracked research artifacts changed.
No live verification (`.verify_snapshot/`, `.verify_reports/` absent).
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` or use an isolated venv before any driver, `check.sh`, or verification run.

This file supersedes `handoff_2027-01-01T04-01-31Z_INITIAL_TASK.md` (HEAD `36fae6dc`, now committed in `d7ee2618`) and, transitively, `handoff_2027-01-01T03-59-32Z_INITIAL_TASK.md` (HEAD `427daccd`) and all prior timestamped root handoffs. The newest timestamped lowercase `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias. The 04:01:31Z handoff exists only as history and must not be treated as the initial task.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff:

1. Confirm `git status --short --branch` and the three guards below still pass.
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that instead; write a new handoff only at the end and only if requested. This session is itself part of a long handoff-refresh history; do not treat another handoff as a substitute for the user's actual work.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped lowercase file at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff.
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD; check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim (no numpy needed):
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
   - Provision dependencies first: system Python 3.12.3 has **no numpy**; use an isolated venv or `pip install -r requirements.txt`.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min quick), `--extended` (~21 min, 26 drivers), or `--full` (~15 min, E042 n_sim=50 + 96-config grid). Recover with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing grid gates needs a dedicated pre-registered confirmatory run with a full placebo before promotion.

## Baseline verified at handoff time (2027-01-01T04-03Z)

- HEAD `d7ee2618` == `origin/main` (0/0); working tree clean before this handoff.
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- The three SHA guards pass at 2027-01-01T04-03Z:
  - `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0)
  - `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0)
  - `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0)

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. Note: `check.sh` needs the dependency stack; system Python lacks numpy, so provision it first (e.g. `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`).

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                    # fast (~seconds): goldens clean, golden baseline, data coverage, optimizer determinism
SEED=42 python3 run_all_verification.py           # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min, 26 drivers, numeric_tol=1e-4
SEED=42 python3 run_all_verification.py --full     # ~15 min, E042 n_sim=50 + 96-config grid
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative.
6. Closed — do not reopen: E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift (0 differences after the E050 exact active-set solver, commit `72dc947`).
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create the real workflow from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Durability: timestamped file at repo root + `ledger/HANDOFF.md` mirror + repointed generic aliases; no substantive change = no new handoff. This handoff exists because it was explicitly requested; the next session should not create another one unless a substantive handoff or request occurs.
10. Do not re-count, clean up, or "fix" the long history of handoff files and ledger entries; they are retained history.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested; the session checkpoint controller commits at its next checkpoint). The tree will be dirty only by the new timestamped handoff file, the `ledger/HANDOFF.md` mirror, and the repointed generic alias symlinks; `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged; the three SHA guards pass. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks.

## Files to Know

- `AGENTS.md`
- `handoff_2027-01-01T04-03-11Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (mirror, identical)
- `kilo_handoff.md` (symlink mirror, repointed to this file)
- `handoff_2027-01-01T04-01-31Z_INITIAL_TASK.md` (previous sibling, superseded, now committed in `d7ee2618`)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root; do **not** pass `--help` — it is treated as a filename)
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session. Do not manufacture another handoff as a substitute for work.
