# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-26T22:44:00Z
**HEAD:** `f71f7e54` (`chore(kilo): checkpoint agent session`), == `origin/main` (clean, 0 ahead / 0 behind)
**Branch:** `main`
**Working tree at handoff:** clean before this handoff's mirror updates; no live verification (`.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent). The only post-handoff changes are this handoff's tracked mirrors and generic alias symlinks (see below); `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged.
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). No open research task.
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` (or use an isolated venv) before any driver, `check.sh`, or verification run.

> **Staleness correction:** the root `handoff_2026-12-26T22-42-19Z_INITIAL_TASK.md` and the other 2026-12-26T22:41–22:42Z copies contain stale text dated `2026-12-26T19:09:52Z`. They are superseded by this file. Ignore every `handoff_*_INITIAL_TASK.md` / `HANDOFF_*` / `*_INITIAL_TASK*` file that is not this exact timestamp; this file and the mirrored copies below are authoritative.

---

## INITIAL TASK MESSAGE — copy/paste for the next session

Read `AGENTS.md` in full, then this file (or `ledger/HANDOFF.md`, mirrored identically). If the only task supplied is this handoff:

1. Re-confirm `git status --short --branch` and current HEAD; check `.verify_snapshot/ACTIVE.json` for a live verification run.
2. Re-run the three pure-SHA-256 guards and report the results verbatim:
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
   ```
3. Report that the handoff is current and **stop**. Do not create another handoff, run the verification suite, start new research, or invent work.

If a different substantive task was supplied: provision dependencies first (`pip install -r requirements.txt`), re-run the three guards, check for a live `.verify_snapshot/`, then execute that task. Before experiment or verification work, run `SEED=42 bash scripts/check.sh` (or `make check`) as a prerequisite gate. Verification and new research only on explicit user request.

Do not create another handoff for this request. Create one only when a new substantive task arrives or at the end of substantive work, and only if requested. Do not refresh merely because a handoff exists.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff: follow the INITIAL TASK MESSAGE above, re-confirm the clean tree and the three guards, report completion, and stop. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## Loop control — avoid a refresh spiral

This handoff exists only because the current request explicitly asked for an initial task message. It is the terminal artifact for that request. The 2026-12-26T22:41–22:42Z copies were stale refreshes and are not to be repeated. Do not refresh again merely because a prior handoff exists; create one only when a new substantive task arrives or at the end of substantive work, and only if requested. When writing, repoint generic aliases and sync mirrors, but do not revert them to force a clean tree; committing handoff files is optional and only if explicitly requested.

## Baseline verified at handoff time (2026-12-26T22:44Z)

- HEAD `f71f7e54` == `origin/main`; working tree clean before this handoff's mirror updates.
- Guards just re-run and passing:
  - `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
  - `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
  - `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- `data/panel.parquet` absent/untracked (carried forward); do not treat as a missing tracked input.
- Last workflow run: `51993503090` (Kilo General Agent Loop) completed `2026-12-26T19:12:13Z`; 12 sessions started, 11 completed, 1 failed; no open research item. The 22:41–22:42 handoff copies are stale and ignored.

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. It requires the dependencies listed above.

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                 # fast (~seconds): goldens clean, golden baseline, data coverage, optimizer determinism
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min, 26 drivers, numeric_tol=1e-4
SEED=42 python3 run_all_verification.py --full      # ~15 min, E042 n_sim=50 + 96-config grid
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

Expected extended result: all 18 extended drivers reproduce with **0 differences** (last measured 2026-11-23T05:17Z, numpy 2.5.4 / scipy 1.18.1). Do **not** re-pin goldens to silence drift — none remains; re-pin only for a deliberate code change recorded in the ledger first (E050 precedent).

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative.
6. Closed — do not reopen: E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift (0 differences after the E050 exact active-set solver, commit `72dc947`).
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create the real workflow from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Durability: this timestamped file at repo root + identical tracked mirrors (`.handoff.md`, `ledger/HANDOFF.md`, `kilo_handoff.md`) + repointed generic aliases; no substantive change = no new handoff.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree is dirty only by the modified tracked handoff mirrors (`.handoff.md`, `ledger/HANDOFF.md`, `kilo_handoff.md`), the 611 repointed generic alias symlinks, and the untracked new timestamped file; `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged, and the three SHA guards pass. Do not revert the handoff mirrors or aliases to force a clean tree; commit only if the user explicitly asks.

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-26T22-44-00Z_INITIAL_TASK.md` (this file, authoritative)
- `.handoff.md` (tracked canonical mirror, identical)
- `ledger/HANDOFF.md` (tracked mirror, identical)
- `kilo_handoff.md` (tracked mirror, identical)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root)
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or any identical mirror). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Do not create another handoff for this request.

(End of file)
