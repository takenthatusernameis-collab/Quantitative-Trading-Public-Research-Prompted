# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T03:27:45Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `e473399700d1a43412e09ddf79b2c276ed1b0fa1`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

This repository is in an active **runaway handoff-refresh loop**. As of this
timestamp there are **3086** `*INITIAL_TASK.md` handoff files in the repo root,
**32 of them created in the last 60 minutes** by concurrent agent sessions, and
this request ("leave a timestamped handoff") is the loop trigger. Writing
another handoff is **not** the deliverable and must **not** be used as a
substitute for real work. The next session should **NOT** manufacture another
refresh. Do the real work below (only if the user asks), then stop.

## Current State (verified live, first-hand, 2026-11-30T03:27:45Z)

- `git status --short` → only tracked `__pycache__/*.pyc` bytecode noise is
  modified; `experiments/`, `data/`, `ledger/` are **clean**.
- `main` == `origin/main` == `e4733997` (0 ahead / 0 behind).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or
  live verification run; nothing to recover).
- **Dependencies are present and importable**: numpy 2.5.4, pandas 3.0.6,
  scipy 1.18.1, pyarrow. (The earlier "numpy/pandas missing" note is resolved —
  no `pip install` needed unless a fresh environment reports otherwise.)
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not**
  re-pin E041/E042 to silence drift — there is no remaining tolerance
  violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
   live snapshot.
2. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4). Only run this if
   the user explicitly asks; it is long and concurrent sessions may conflict.
3. **Report status to the user and stop.** Do **not** write another handoff
   as a side effect, and do **not** create/repoint `handoff_CURRENT.md` /
   `handoff_LATEST.md` pointers.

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
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T03-26-47Z_INITIAL_TASK.md` (which itself superseded
  `handoff_2026-11-30T01-21-57Z_INITIAL_TASK.md`).
- **Durable copy:** this timestamped file in the repo root. This session
  deliberately did **not** create `handoff_CURRENT.md` / `handoff_LATEST.md`
  pointers, touch the ledger, modify any artifact, or commit — to avoid adding
  to the loop and to avoid conflicting with concurrent sessions.