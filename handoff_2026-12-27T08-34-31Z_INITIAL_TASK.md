# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-27T08-34-31Z
**HEAD:** `3254c999` (`chore: capture completed workflow run diagnostics`), equal to `origin/main` (0 commits ahead)
**Branch:** `main`
**Working tree at handoff:** clean before this handoff's mirror/alias updates; no live verification (`.verify_snapshot/` and `.verify_reports/` absent). `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged.
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). No open research task.
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy`, `pandas`, `scipy`, `pyarrow`, `statsmodels`, `yfinance` all MISSING). Run `pip install -r requirements.txt` (or use an isolated venv) before any driver, `check.sh`, or verification run.

> **Supersession / staleness correction:** this file supersedes every older `handoff_*_INITIAL_TASK.md`, `HANDOFF_*`, and `*_INITIAL_TASK*` file. The newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias. This one re-verifies HEAD as `3254c999` (equal to `origin/main`) and re-syncs the mirrors and generic aliases. It supersedes `handoff_2026-12-27T02-04-03Z_INITIAL_TASK.md`, which is now stale: it recorded HEAD `6aeaf259` (equal to `origin/main` at that time), but HEAD has since advanced to `3254c999`, also equal to `origin/main`.

---

## INITIAL TASK MESSAGE — copy/paste for the next session

This handoff was created at the user's explicit request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."* That request is handoff-only. There is no new research or verification task.

Read `AGENTS.md` in full, then this file (or `ledger/HANDOFF.md`, mirrored identically). If the only task supplied is this handoff:

1. Re-confirm `git status --short --branch` and current HEAD; check `.verify_snapshot/ACTIVE.json` for a live verification run.
2. Provision dependencies first (`pip install -r requirements.txt`), then re-run the three pure-SHA-256 guards and report the results verbatim:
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

---

## Loop control — avoid a refresh spiral

This handoff exists only because the current request explicitly asked for an initial task message. It is the terminal artifact for that request. Do not refresh again merely because a prior handoff exists; create one only when a new substantive task arrives or at the end of substantive work, and only if requested. When writing, repoint generic aliases and sync mirrors, but do not revert them to force a clean tree; committing handoff files is optional and only if explicitly requested.

---

## Baseline verified at handoff time (2026-12-27T08-34Z)

- HEAD `3254c999`, equal to `origin/main` (0 commits ahead); working tree clean before this handoff's mirror/alias updates.
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- `data/panel.parquet` absent/untracked (carried forward); do not treat as a missing tracked input. The pinned 2026-10-12 and 2026-10-11 vintages in `data/` remain tracked and unchanged.
- The three pure-SHA-256 guards were **not** executed in this session because the required Python dependencies are not installed (see Dependencies above). Provision deps, then run them as the prerequisite gate in the next session. Do not treat a missing dependency as a repository defect.
- The full `SEED=42 bash scripts/check.sh` gate was **not** executed in this session (deps missing). Its pure-SHA component is the three guards above.

---

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. It requires the dependencies listed above.

---

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                 # fast (~seconds): goldens clean, golden baseline, data coverage, optimizer determinism, convention robustness
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min, 26 drivers, numeric_tol=1e-4
SEED=42 python3 run_all_verification.py --full      # ~15 min, E042 n_sim=50 + 96-config grid
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

Expected extended result: all 18 extended drivers reproduce with **0 differences** (last measured 2026-11-23T05:17Z, numpy 2.5.4 / scipy 1.18.1). Do **not** re-pin goldens to silence drift — none remains; re-pin only for a deliberate code change recorded in the ledger first (E050 precedent).

---

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative.
6. Closed — do not reopen: E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift (0 differences after the E050 exact active-set solver, commit `72dc947`).
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create the real workflow from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Durability: timestamped file at repo root + `ledger/HANDOFF.md` and `kilo_handoff.md` mirrors + repointed generic aliases; no substantive change = no new handoff.
10. Handoff history: ~1,957 tracked entries under `handoff/` (plus ~1,498 under `.handoff/`) from prior sessions. Historical clutter, not a source of truth. The newest timestamped root file plus the two mirrors is canonical. Do not add new aliases or prune history without explicit approval.

---

## Post-handoff working-tree state

This handoff was written at the user's explicit request. It is intentionally left uncommitted (no commit was requested). The tree is dirty only by the new timestamped handoff file, the `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies, and repointed generic aliases; `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged; the three SHA guards cannot run until deps are provisioned. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks. The harness may checkpoint the tree automatically.

---

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-27T08-34-31Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (mirror, identical)
- `kilo_handoff.md` (mirror, identical)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root)
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`
- Legacy clutter: `handoff/` and `.handoff/` alias trees — historical only, not authoritative.

---

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

(End of file)
