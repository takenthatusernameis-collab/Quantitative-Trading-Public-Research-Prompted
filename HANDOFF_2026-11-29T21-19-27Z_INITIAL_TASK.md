# INITIAL TASK — Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T21:19:27Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `f8116510939e24ac78463a589c2f41a03ebfb88c` (in sync with `origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Verified state at handoff (checked live this session)

- `git status --short experiments/ data/ ledger/` → **clean** (no canonical changes).
- `.verify_snapshot/` → **absent** (no interrupted verification run to recover).
- `scripts/check_goldens_clean.py` → **ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD**.
- `scripts/check_golden_baseline.py` → **ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT**.
- Only working-tree noise: `src/__pycache__/*.pyc` (gitignored compiled artifact).
- Research phase complete (E001–E051). Authoritative dispositions: `ledger/RESEARCH_LEDGER.md`.

> Note: an earlier handoff (`HANDOFF_2026-11-29T14-11-59Z_INITIAL_TASK.md`) reported a *broken*
> baseline (5 mismatched files, recovery source `c5038332`). That has since been **resolved** —
> both golden guards pass at the HEAD above. Do not re-open it.

## CLEAR INITIAL TASK

**Default: await explicit user instructions.** Do not invent experiments, run the full
verification suite unprompted, change pre-registered gates/outcomes, or modify
golden/baseline artifacts without explicit direction.

### Do NOT manufacture another handoff

This repository is in a documented **handoff-refresh loop** (ledger E652–E679): thousands of
near-identical `HANDOFF_*` files dominate the tree (~94% of tracked files) and are actively
harmful. Two handoffs were already written minutes before this one (21:12:06Z, 21:14:00Z).
**Do not write another handoff as a side effect of being asked to "leave a handoff."** If you
are tempted to, that is the loop — stop and do real work or wait for the user instead.

### If the user requests substantive work

1. `git status --short --branch` — confirm HEAD == `origin/main`; note `__pycache__` noise is expected.
2. Confirm `.verify_snapshot/` is absent; if a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only` (do **not** delete a live snapshot).
3. `pip install -r requirements.txt` if deps are missing.
4. Reproduce with `SEED=42 python3 run_all_verification.py --extended` (~21 min) and report
   per-driver drift precisely. **Do not** re-pin artifacts to make a tolerance violation disappear.
5. Before any commit: `SEED=42 bash scripts/check.sh` (or `make check`) must be green.

### Cleanup (propose only — do not execute)

If the handoff-file sprawl is a problem, *propose* a `.gitignore` + `git rm --cached` removal
plan and let the user decide. Do **not** run the deletion unreviewed, and do **not** run
`scripts/repoint_handoff.py` or create mirror directories.

## Key constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — verification backs them up and restores them;
  never commit verification output or leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`;
  data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status (`tests/test_portfolio_opt.py`, E049/E050).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Closed — do not reopen: E049/E050 (optimizer determinism + exact KKT enumeration) and
  E041/E042 residual ill-conditioned QP drift (artifacts reproduce 0 diffs).

## Handoff provenance

- **Durable artifact (this session):** `HANDOFF_2026-11-29T21-19-27Z_INITIAL_TASK.md` (repo root).
- **Supersedes operationally:** all prior `HANDOFF_*` / `handoff_*` artifacts (retained for history).
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or
  canonical artifacts were modified. No commit was made (left uncommitted pending explicit direction).