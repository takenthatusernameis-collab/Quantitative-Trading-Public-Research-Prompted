# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T04:35:16Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` @ `46af711a` (checkpoint)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop** (entries E052, E053,
E054, …): this same "leave a timestamped handoff" request has repeatedly been
answered by writing *another* handoff instead of doing work. This file is **not**
the deliverable and must **not** be used as a substitute for the real work below.
The next session should **NOT** manufacture another refresh. Do the real work,
then stop.

## Current State (verified live, first-hand, 2026-12-01T04:35:16Z)

- `main` == HEAD; `experiments/`, `data/`, `ledger/` working trees are **clean**
  (no golden drift, no captured verification output).
- `.verify_snapshot/` does **not** exist → no live / interrupted verification run.
  If a future session finds a live `ACTIVE.json` owner, recover with
  `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live
  snapshot.
- **Dependencies were provisioned this session** (`pip install -r requirements.txt`):
  numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, statsmodels 0.15.0 — all importable.
- **`SEED=42 bash scripts/check.sh` → ALL CHECKS PASSED** (convention robustness,
  golden-baseline pin, goldens-clean, data-coverage, and all 27 driver
  import/compile checks).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not** re-pin
  E041/E042 to silence drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`.
2. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4). Deps are already
   installed, so this can start immediately.
3. **Report status to the user and stop.** Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recover with `--restore-only` (or `git checkout
  <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # already done this session
SEED=42 bash scripts/check.sh                        # fast offline guards (PASSED)
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
SEED=42 python3 run_all_verification.py --extended   # ~21 min, 18 drivers
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-12-01T04-33-47Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session provisioned dependencies and ran the fast guard suite (all
  passed). It deliberately did **not** touch the ledger, modify any artifact, or
  commit — to avoid adding to the loop and to avoid conflicting with concurrent
  sessions.

(End of file)