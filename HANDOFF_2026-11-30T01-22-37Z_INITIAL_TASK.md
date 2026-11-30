# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T01:22:37Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `0b23503bc429de63617b0cb508bc58374a918e95`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: this same
"leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. This file is **not** the
deliverable and must **not** be used as a substitute for the real work
below. The next session should **NOT** manufacture another refresh. Do the
real work, then stop.

## Current State (verified live, first-hand, 2026-11-30T01:22:37Z)

- `git status --short` → **empty** (working tree fully clean; the earlier
  `__pycache__/*.pyc` bytecode noise is gone).
- `main` == `origin/main` == `0b23503b` (0/0 ahead/behind). HEAD advanced
  two checkpoint commits past the prior handoff's `3eee9ace`.
- `experiments/`, `data/`, `ledger/` → clean (no diff vs HEAD).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or
  live verification run; nothing to recover).
- **Env gap confirmed:** `numpy` / `pandas` are **not importable**
  (`ModuleNotFoundError: No module named 'numpy'`). Run
  `pip install -r requirements.txt` before any driver/verification step.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not**
  re-pin E041/E042 to silence drift — there is no remaining tolerance
  violation.
- Pointer files `handoff_CURRENT.md` / `handoff_LATEST.md` exist but are
  stale (target `../handoff_2026-11-30T00-22-42Z_INITIAL_TASK.md`). This
  timestamped file is the durable record; do not repoint/alias as the
  deliverable.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Provision dependencies** — `pip install -r requirements.txt`
   (numpy/pandas confirmed missing; verify importable afterward).
2. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
   live snapshot.
3. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4).
4. **Report status to the user and stop.** Do **not** write another handoff
   as a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit
  status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` /
  `ledger/data_baseline.json`, run `check_golden_baseline.py --update`,
  overwrite goldens, create `.github/workflows/` CI gates, or commit — unless
  the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — confirm deps
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T01-21-57Z_INITIAL_TASK.md` (HEAD `3eee9ace`).
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session deliberately did **not** touch the ledger, modify any artifact,
  create pointer aliases, or commit — to avoid adding to the loop and to avoid
  conflicting with concurrent sessions.