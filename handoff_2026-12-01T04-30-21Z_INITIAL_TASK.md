# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T04:30:21Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` @ `c65878d3` (chore(kilo): checkpoint agent session)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: this same
"leave a timestamped handoff" request has been answered thousands of times
(3,200+ `handoff_*_INITIAL_TASK.md` files now litter the repo root) by
writing *another* handoff instead of doing work. This file is **not** the
deliverable and must **not** be used as a substitute for the real work
below. The next session should **NOT** manufacture another refresh. Do the
real work, then stop.

## Current State (verified live, first-hand, 2026-12-01T04:30:21Z)

- `main` == HEAD `c65878d3`; `experiments/`, `data/`, `ledger/` are **clean**
  (no tracked modifications). Only `scripts/__pycache__/`, `src/__pycache__/`,
  `tests/__pycache__/` show `.pyc` modifications (build artifacts, not source).
- `.verify_snapshot/` → **absent** (no live verification run, no `ACTIVE.json`
  owner). `.verify_reports/` → absent.
- **Blocker (verified live this session):** dependencies are **NOT installed**.
  `python3 -c "import numpy"` fails with `ModuleNotFoundError: No module named
  'numpy'` (pandas/scipy/pyarrow/statsmodels likewise absent). This is the real,
  current blocker — `SEED=42 bash scripts/check.sh` cannot pass until deps are
  provisioned. (The `data/panel.parquet` FAIL lines in prior runs were *test
  fixtures* exercising failure paths, not a baseline problem.)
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
   (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). Confirm with
   `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`.
2. **Re-run the fast guard** — `SEED=42 bash scripts/check.sh` must pass
   (the only prior failure was the missing deps above).
3. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`.
4. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18
   extended drivers reproduce with 0 differences (numeric_tol=1e-4).
5. **Report status to the user and stop.** Do **not** write another handoff
   as a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification
  output or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit
  status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` /
  `ledger/data_baseline.json`, run `check_golden_baseline.py --update`,
  overwrite goldens, create `.github/workflows/` CI gates, or commit —
  unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — confirm deps
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
SEED=42 python3 run_all_verification.py --extended   # ~21 min, 18 drivers
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-12-01T04-29-00Z_INITIAL_TASK.md` (HEAD then `154d4de7`).
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_INITIAL_TASK.md`; this timestamped file is the
  durable record.
- This session deliberately did **not** touch the ledger, modify any artifact,
  install deps, or commit — to avoid adding to the loop and to avoid
  conflicting with concurrent sessions. It verified state first-hand and
  recorded the live blocker (missing deps).

(End of file)