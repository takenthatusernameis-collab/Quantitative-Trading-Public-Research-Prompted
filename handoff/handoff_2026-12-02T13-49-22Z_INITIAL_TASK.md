# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-02T13:49:22Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `d0cd9fb116386fb81eb7b023451e4859558aae88` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and the prior handoffs document a **runaway handoff-refresh loop**:
this same "leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. Evidence, first-hand, at the
time of writing:

- Many handoffs already exist for **2026-12-02** (e.g.
  `handoff_2026-12-02T12-55-20Z_INITIAL_TASK.md`,
  `handoff_2026-12-02T12-54-24Z_INITIAL_TASK.md`,
  `handoff_2026-12-02T12-49-53Z_INITIAL_TASK.md`,
  `handoff_2026-12-02T11-54-13Z_INITIAL_TASK.md`).
- HEAD advanced from `25f5c0b9` (recorded in the 12:55:20Z handoff) to
  `d0cd9fb1` (current) with no research change — checkpoint churn, not work.

This file is **not** the deliverable and must **not** be used as a substitute
for the real work below. The next session should **NOT** manufacture another
refresh. Do the real work, then stop.

## Current State (verified live, first-hand, 2026-12-02T13:49:22Z)

- `git status --short` → only `src/__pycache__/cache_keys.cpython-312.pyc`
  (ignored bytecode noise) is modified; `experiments/`, `data/`, `ledger/`
  are clean.
- `main` == `d0cd9fb1` (HEAD).
- `.verify_snapshot/` → **absent** (no interrupted or live verification run;
  nothing to recover). `.verify_reports/` → **absent**.
- **Dependencies are NOT installed** — `python3 -c "import numpy"` →
  `ModuleNotFoundError: No module named 'numpy'`. `pip` 24.0 (Python 3.12)
  is available. This is the single concrete blocker to any reproduction.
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
   (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; numpy is currently
   missing). Confirm `python3 -c "import numpy, pandas, scipy, pyarrow,
   statsmodels"` succeeds.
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
  `git checkout <pinned-commit> -- experiments/<file>`; the pinned commit is
  the last one whose SHA-256 matches `ledger/golden_baseline.json`).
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
  `handoff_2026-12-02T12-55-20Z_INITIAL_TASK.md` (and the earlier 2026-12-02
  handoffs listed above).
- **Durable copies:** this timestamped file in the repo root, `handoff/`, and
  `.kilo/handoff/`. Concurrent agent sessions may repoint
  `handoff_CURRENT.md` / `handoff_LATEST.md`; this timestamped file is the
  durable record.
- This session deliberately did **not** touch the ledger, modify any artifact,
  install packages, run verification, or commit — to avoid adding to the loop
  and to avoid conflicting with concurrent sessions.

(End of file)