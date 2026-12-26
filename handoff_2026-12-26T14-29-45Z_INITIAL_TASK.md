# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-26T14-29-45Z
**HEAD:** `ef87ce9e4f2efad343ec47b3c41ea5fd6815dff7` (== `origin/main`; latest commit `chore(kilo): checkpoint agent session`)
**Branch:** `main`
**Working tree:** clean at write time; this handoff plus its mirrors/aliases intentionally left uncommitted
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Provision with `pip install -r requirements.txt` or an isolated venv before any driver or verification run.

This file supersedes `handoff_2026-12-26T14-29-18Z_INITIAL_TASK.md` (and the `ledger/HANDOFF.md` / `kilo_handoff.md` mirrors of that content). The newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias.

**Refresh note:** This is a refresh written in response to a new handoff request; it carries no new substantive work or research findings. Do not refresh again merely because a prior handoff exists; create one only when a new substantive task arrives or at the end of substantive work, and only if requested.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff:

1. Confirm `git status --short --branch` and current HEAD; re-run the three guards below and record results verbatim.
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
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
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min quick), `--extended` (~21 min, 26 drivers), or `--full` (~15 min). Recover with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing grid gates needs a dedicated pre-registered confirmatory run with a full placebo before promotion.

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. Note: `check.sh` includes `verify_convention_robustness.py` and tests that need the dependency stack; system Python lacks numpy, so provision it first.

## Baseline verified at handoff time (2026-12-26T14:29Z)

- HEAD `ef87ce9e4f2efad343ec47b3c41ea5fd6815dff7` == `origin/main` (latest `chore(kilo): checkpoint agent session`); working tree clean except the new handoff file/mirrors/aliases below.
- No `.verify_snapshot/` or `.verify_reports/` present (no live verification).
- `data/panel.parquet` absent/untracked (carried forward); do not treat as missing tracked input.
- HEAD advanced from `bbd2c9a5` (cited in the prior handoff) to `ef87ce9e` via a checkpoint commit between handoffs; no research/source change is outstanding.
- Guards all pass at this timestamp (verbatim):
  - `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`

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
9. Durability: timestamped file at repo root + `ledger/HANDOFF.md` and `kilo_handoff.md` mirrors + repointed generic aliases; no substantive change = no new handoff.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree is dirty only by the new timestamped handoff file, the `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies, and repointed generic aliases; `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged; the three SHA guards pass. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks.

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-26T14-29-45Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (mirror, identical)
- `kilo_handoff.md` (mirror, identical)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root)
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

(End of file)
