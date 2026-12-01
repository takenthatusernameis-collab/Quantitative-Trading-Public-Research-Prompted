# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T14-05-17Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `81691a01165b1fef36098700eccc2ce8e69dfce1`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: the same
"leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. This file is **not** the
deliverable and must **not** be used as a substitute for real work. The next
session should **NOT** manufacture another refresh. Do the real work, then
stop.

## What THIS session actually did (first-hand, 2026-12-01T14:05:17Z)

Unlike a pure refresh, this session unblocked the environment:

1. **Provisioned dependencies** — `pip install -r requirements.txt`
   succeeded. Installed: numpy 2.5.4, pandas 3.0.6, scipy 1.18.1,
   pyarrow 26.0.0, statsmodels 0.15.0, yfinance 1.7.0 (+ transitive deps).
   `python3 -c "import numpy,pandas,scipy,pyarrow,statsmodels,yfinance"`
   → `all imports OK`. (Previously all were `ModuleNotFoundError`.)
2. **Ran the fast offline integrity check** —
   `SEED=42 bash scripts/check.sh` → `ALL VERIFICATIONS PASSED` /
   `=== All checks passed ===`; all 27 experiment drivers report
   `calls+imports OK`.

No ledger entry, artifact, golden, or commit was touched.

## Current State (verified live, first-hand, 2026-12-01T14:05:17Z)

- `git status --short` → only `src/__pycache__/cache_keys.cpython-312.pyc`
  (bytecode noise) is modified; `experiments/`, `data/`, `ledger/` clean.
- `main` == `origin/main` == `81691a01` (0/0 ahead/behind).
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

1. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
   live snapshot.
2. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4). Deps are now
   installed, so this should run offline.
3. **Report status to the user and stop.** Do **not** write another handoff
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
pip install -r requirements.txt                      # already done this session
SEED=42 bash scripts/check.sh                        # fast offline guards (green)
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-12-01T14-02-21Z_INITIAL_TASK.md` (generic template refresh).
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session provisioned deps and ran the fast check only — it deliberately
  did **not** touch the ledger, modify any artifact, or commit, to avoid
  adding to the loop and to avoid conflicting with concurrent sessions.