# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T23:31:31Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `ad1f824d2027da39a58162cb211f8b1cf1bc9256`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: this same
"leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. This file is **not** the
deliverable and must **not** be used as a substitute for the real work
below. The next session should **NOT** manufacture another refresh. Do the
real work, then stop.

## Current State (verified live, first-hand, 2026-11-30T23:31:31Z)

- `git status --short` → only tracked `__pycache__/*.pyc` bytecode noise is
  modified; `experiments/`, `data/`, `ledger/` are clean.
- `main` == `origin/main` == `ad1f824d` (0/0 ahead/behind).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or
  live verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not**
  re-pin E041/E042 to silence drift — there is no remaining tolerance
  violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Provision dependencies** — `pip install -r requirements.txt`
   (numpy/pandas were previously reported missing; confirm importable).
2. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`.
3. **Run the fast convention-robustness gate** — `SEED=42 bash scripts/check.sh`
   (offline, seconds). Must pass with no golden mismatch.
4. **Run quick verification** — `SEED=42 python3 run_all_verification.py`
   (~8 min) to confirm reproducibility; restore goldens afterward if
   interrupted.

**Stop after completing the requested real work. Do not write another handoff.**
">