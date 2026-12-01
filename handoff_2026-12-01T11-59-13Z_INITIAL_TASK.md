# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T11:59:13Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` @ `e3b47be5` (`chore: capture completed workflow run diagnostics`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and prior handoffs document a **runaway handoff-refresh loop**: the
"leave a timestamped handoff" request has repeatedly been answered by writing
*another* handoff instead of doing real work. This file is **not** the
deliverable and must **not** be used as a substitute for the real work below.
The next session should **NOT** manufacture another refresh. Do the real work,
then stop.

## Current State (verified live, first-hand, 2026-12-01T11:59:13Z)

- `main` == HEAD == `e3b47be5`; `git status --short` is **empty** (clean tree).
- `.verify_snapshot/` → **absent** (no live verification run, nothing to recover).
- `.verify_reports/` → **absent**.
- `handoff_CURRENT.md` / `handoff_LATEST.md` currently point at the older
  `2026-12-01T04:35:16Z` handoff (HEAD `46af711a`); this timestamped file is the
  durable record and supersedes it.
- **Dependencies are NOT installed** in this environment:
  `import numpy` → `ModuleNotFoundError`. Step 1 below is mandatory before any
  verification command.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not** re-pin
  E041/E042 to silence drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   numpy/pandas/scipy importable (`python3 -c "import numpy,pandas,scipy"`).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live
   snapshot.
3. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4).
4. **Report status to the user and stop.** Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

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
  `handoff_CURRENT.md` / `handoff_LATEST.md` @ `2026-12-01T04:35:16Z`
  (HEAD `46af711a`).
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session deliberately did **not** touch the ledger, modify any artifact,
  install deps, or commit — to avoid adding to the loop and to avoid conflicting
  with concurrent sessions.

(End of file)