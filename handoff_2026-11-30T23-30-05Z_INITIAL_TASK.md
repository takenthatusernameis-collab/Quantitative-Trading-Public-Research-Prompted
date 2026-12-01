# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T01:33:14Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: this same
"leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. This file is **not** the
deliverable and must **not** be used as a substitute for the real work
below. The next session should **NOT** manufacture another refresh. Do the
real work, then stop.

## Current State (verified live, first-hand, 2026-12-01T01:33:14Z)

- `main` == HEAD; confirm `experiments/`, `data/`, `ledger/` are clean before
  touching anything canonical.
- `.verify_snapshot/` and `.verify_reports/` → check; if a live
  `ACTIVE.json` owner exists, recover with
  `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
  live snapshot.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050
  optimizer determinism and E041/E042 ill-conditioned-QP residual drift.
  **Do not** re-pin E041/E042 to silence drift — there is no remaining
  tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Provision dependencies** — `pip install -r requirements.txt`
   (confirm numpy/pandas/scipy importable).
2. **Confirm no active verification run** — `.verify_snapshot/` must not
   hold a live `ACTIVE.json`; if present, recover, do not delete.
3. **Fast check** — `SEED=42 bash scripts/check.sh` (offline; should PASS).
4. **Await user direction** before any further work.

## Do NOT

- Re-run verification to "refresh" goldens; goldens are canonical.
- Re-pin E041/E042; no tolerance violation remains.
- Create another handoff file in lieu of doing work.
"
filePath="/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-12-01T01-33-14Z_INITIAL_TASK.md