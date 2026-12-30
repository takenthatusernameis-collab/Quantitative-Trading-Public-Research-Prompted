# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-30T22-35-28Z
**HEAD:** `9f24b9d3` (`9f24b9d3`), == `origin/main` (0 ahead / 0 behind via `git rev-list --left-right --count origin/main...HEAD`)
**Branch:** `main`
**Working tree:** clean at baseline (`git status --short --branch` shows only `## main...origin/main`).
No live verification (`.verify_snapshot/` and `.verify_reports/` absent).
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` or use an isolated venv before any driver, `check.sh`, or verification run.

This file supersedes `handoff_2026-12-30T22-34-29Z_INITIAL_TASK.md` and all prior timestamped root handoffs. The newest timestamped lowercase `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias.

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
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing grid gates requires a dedicated pre-registered confirmatory run with a full placebo before promotion.

## Baseline verified at handoff time (2026-12-30T22-35Z)

- HEAD `9f24b9d3` == `origin/main` (0/0); working tree clean before this handoff.
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- All three pure SHA guards pass, re-run at this handoff:
  - `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`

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
8. Durability: timestamped file at repo root + `ledger/HANDOFF.md` mirror + repointed generic aliases; no substantive change = no new handoff. At this handoff, `scripts/repoint_handoff.py` repointed the generic aliases and `ledger/HANDOFF.md` was rewritten as this file's identical mirror.

## Loop guard (important)

This repo carries a documented runaway handoff-refresh loop (ledger E652–E821; ~9,000+ root handoff artifacts). This file exists **only** because the user explicitly asked for a timestamped initial-task handoff at 2026-12-30T22-35Z. It is a one-off refresh, not a standing mandate. The next session must **NOT** manufacture another handoff as a substitute for work, must **NOT** repeat this refresh without a new explicit user request, and should ignore every stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file except this timestamped file and its identical `ledger/HANDOFF.md` copy. If this session itself hands off, write a new file only when the user asks; do not create mirror directories or alias names beyond the established ones.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree is dirty only by: this new timestamped handoff file (untracked/gitignored); the regular-file mirror `ledger/HANDOFF.md` (updated copy); and the generic aliases under `.kilo/`, `.kilo/handoff/`, `handoff/`, `HANDOFFS/`, `.handoff/`, and root, all of which now point to this file. `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged. Do not revert the aliases to force a clean tree; commit only if the user asks.

**Selecting the current handoff:** use the timestamp token in the filename (`2026-12-30T22-35-28Z`), not directory mtime — repointing updates symlink mtimes, so the newest-by-mtime file may be an alias.

**Handoff-writing note:** never run `cp new_handoff kilo_handoff.md` while `kilo_handoff.md` is a symlink — that follows the link and overwrites the old target. Update the regular mirror `ledger/HANDOFF.md` (or repoint the symlink with the script) instead.

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-30T22-35-28Z_INITIAL_TASK.md` (this file, authoritative)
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

---

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-30T22:35Z (this file timestamped 2026-12-30T22-35-28Z), superseding `handoff_2026-12-30T22-34-29Z_INITIAL_TASK.md` (HEAD `d19a7c59`) and all prior root handoffs. HEAD had moved from `d19a7c59` to `9f24b9d3` via a checkpoint commit, with no research content change.
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or canonical research artifacts were modified. No commit was made (left uncommitted pending explicit direction).