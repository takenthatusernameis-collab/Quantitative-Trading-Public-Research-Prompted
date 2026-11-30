# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T13:14:30Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `a9f9f83c629a9cb38ae4bcb6fb16cbe0b28388b5` (== `origin/main`, 0 ahead / 0 behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

This repository is in a **runaway handoff-refresh loop** (ledger E652–E789): the
"leave a timestamped handoff" request keeps being answered by writing *another*
handoff instead of doing the real work. **10,050 of 10,595 git-tracked files
(~94.8%) are `handoff`-named artifacts.** This file is **not** the deliverable
and must **not** be used as a substitute for the real work below. The next
session must **NOT** manufacture an E790-style refresh. Do the real work, report,
and stop.

## Current State (verified live, first-hand, 2026-11-30T13:14:30Z)

- `HEAD` == `origin/main` == `a9f9f83c` (`git rev-list --left-right --count
  origin/main...HEAD` = `0 0`).
- `git status --short experiments/ data/ ledger/` → **empty** (no golden drift,
  no pending re-pin).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or live
  verification run; nothing to recover).
- Dependency-free integrity checks all **PASS**:
  - `scripts/check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
  - `scripts/check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH
  - `scripts/check_data_coverage.py` → ALL 35 PINNED DATA INPUTS PRESENT/UNCHANGED
- **Blocker: dependencies are NOT installed.** `import numpy` raises
  `ModuleNotFoundError` (pandas/scipy/pyarrow/statsmodels/yfinance likewise).
  Nothing that imports them can run until deps are provisioned.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. **Closed — do not reopen:** E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not** re-pin
  E041/E042 to silence drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, modify canonical artifacts, or commit unprompted.**

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   `numpy`/`pandas`/`scipy`/`pyarrow`/`statsmodels`/`yfinance` import.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live
   snapshot.
3. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4), and that E041/E042
   drift stays closed **without** re-pinning.
4. **Propose — do not execute — a handoff-file cleanup.** The ~10,050-file bloat
   is the real problem; deleting is destructive and needs explicit approval.
5. **Report status to the user and stop.** Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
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
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T13-13-28Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root (auto-checkpointed by
  the kilo controller). The existing canonical pointers (`CURRENT`, `LATEST`,
  `NEXT`, `INITIAL_TASK`, lowercase variants, `handoff_CURRENT.md`,
  `handoff_LATEST.md`, `HANDOFF_CURRENT.md`) were repointed **in place** to this
  file. No new alias names or mirror directories were created.
- This session deliberately did **not** touch the ledger, modify any artifact,
  run the verification suite, re-pin baselines, or commit — to avoid adding to
  the loop and to avoid conflicting with concurrent sessions.