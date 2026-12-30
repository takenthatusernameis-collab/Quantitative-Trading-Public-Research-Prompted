# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-30T22-33-49Z
**HEAD:** `ae7f993e` (`ae7f993e158386712e2dc4ee6a8af55b1f05c9a8`), == `origin/main` (0 ahead / 0 behind via `git rev-list --left-right --count origin/main...HEAD`)
**Branch:** `main`
**Working tree:** clean at baseline before this handoff (`git status --short --branch` shows only `## main...origin/main`).
No live verification (`.verify_snapshot/` and `.verify_reports/` absent).
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` or use an isolated venv before any driver, `check.sh`, or verification run.

This file supersedes `handoff_2026-12-30T22-30-34Z_INITIAL_TASK.md` (HEAD `a469ca6e`, written ~3 min earlier) and all prior timestamped root handoffs. The newer timestamped lowercase `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias.

Note: a `chore(kilo): checkpoint agent session` commit (`ae7f993e`) landed after the prior handoff was written; no substantive work changed. The prior handoff's HEAD `a469ca6e` is stale.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff:

1. Confirm `git status --short --branch` and the three guards below still pass.
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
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

## Baseline verified at handoff time (2026-12-30T22-33Z)

- HEAD `ae7f993e` == `origin/main` (0/0); working tree clean before this handoff.
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- All three pure SHA guards pass: 107/107 pinned golden artifacts match the baseline fingerprint; all committed golden artifacts match HEAD; all 35 pinned data inputs are present, tracked, and unchanged.

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. Note: `check.sh` needs the dependency stack; system Python lacks numpy, so provision it first (e.g. `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`).

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative.
6. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create the real workflow from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
7. Security: never commit secrets/keys.
8. Durability: timestamped file at repo root + `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies + repointed generic aliases; no substantive change = no new handoff. At this handoff, `scripts/repoint_handoff.py` repointed 615 generic aliases (0 bad) and restored/rewrote the mirrors.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree is dirty only by: this new timestamped handoff file (untracked/gitignored); the regular-file mirror `ledger/HANDOFF.md` (updated copy); and the symlink `kilo_handoff.md` plus 614 other generic aliases under `HANDOFFS/`, `.kilo/`, `handoff/`, `.handoff/`, and root, all of which now point to this file. `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks.

**Selecting the current handoff:** use the timestamp token in the filename (`2026-12-30T22-33-49Z`), not directory mtime — repointing updates symlink mtimes, so the newest-by-mtime file may be an alias.

**Handoff-writing note:** never run `cp new_handoff kilo_handoff.md` while `kilo_handoff.md` is a symlink — that follows the link and overwrites the old target. Update the regular mirror `ledger/HANDOFF.md` (or repoint the symlink with the script) instead. An earlier `cp` accidentally overwrote `handoff_2026-12-30T22-29-11Z_INITIAL_TASK.md`; it was restored from `HEAD` (`git show HEAD:<path> > <path>`), and that file is clean again.

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-30T22-33-49Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (regular-file mirror, identical)
- `kilo_handoff.md` (symlink mirror, repointed to this file)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root; do **not** pass `--help` — it is treated as a filename)
- `run_all_verification.py`

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.
