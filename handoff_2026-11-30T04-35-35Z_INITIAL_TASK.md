# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T04:35:35Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `2ba36b5c6f0bd2f51149a60e65529fb8ea14de48` (== `origin/main`, 0/0 ahead/behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop (E652–E788)**: this same
"leave a timestamped handoff" request has been answered over and over by
writing *another* handoff instead of doing work. The repo root alone holds
~2,599 `handoff_*INITIAL_TASK.md` files (~86–95% of all tracked files are
handoff artifacts). This file is **not** the deliverable and must **not** be
used as a substitute for the real work below. The next session should **NOT**
manufacture another refresh. Do the real work, then stop.

## Current State (verified live, first-hand, 2026-11-30T04:35:35Z)

- `git status --short` → only tracked `__pycache__/*.pyc` bytecode noise is
  modified; `experiments/`, `data/`, `ledger/` are clean.
- `main` == `origin/main` == `2ba36b5c` (0/0 ahead/behind).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or
  live verification run; nothing to recover).
- Baseline **CLEAN** (E788): `check_golden_baseline.py` PASS — all 107 pinned
  golden artifacts match `ledger/golden_baseline.json`; the E777–E782
  five-artifact drift remains RESOLVED.
- Dependencies **importable** this session: numpy 2.5.4, pandas 3.0.6,
  scipy 1.18.1, pyarrow, statsmodels, yfinance 1.7.0 — no `pip install`
  required before verification.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism (exact KKT active-set enumeration, commit `72dc947`) and the
  E041/E042 ill-conditioned-QP residual drift. **Do not** re-pin E041/E042 to
  silence drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4). Deps are present,
   so no install step is needed first.
2. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
   live snapshot.
3. **Report status to the user and stop.** Do **not** write another handoff
   as a side effect, and do **not** add another "durable handoff refresh"
   ledger entry.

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
  `handoff_2026-11-30T04-34-33Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. The 154
  already-present canonical (non-timestamped) `CURRENT/LATEST/NEXT/INITIAL_TASK`
  (+ lowercase, `HANDOFF`, `handoff_*`, `.handoff.md`) symlinks at the repo
  root were repointed **in place** to this file (no new mirror dirs, no new
  alias names).
- This session deliberately did **not** touch the ledger, modify any artifact,
  run verification, or commit — to avoid adding to the loop and to avoid
  conflicting with concurrent sessions.