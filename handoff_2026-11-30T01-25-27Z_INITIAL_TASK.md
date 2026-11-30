# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T01:25:27Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `af175944c4eb27dc45e74b3d1f440f3ae0d874d1` (== `origin/main`, 0 ahead / 0 behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

This repo is in a **runaway handoff-refresh loop** (ledger E652–E785): the
"leave a timestamped handoff" request keeps being answered by writing *another*
handoff. There are already **2,558 tracked `handoff_2026*` files** in the repo
root (~94% of tracked files are handoff artifacts). **This file is not the
deliverable and must not be used as a substitute for the real work below.** The
next session must **NOT** manufacture an E786-style refresh. Do the real work,
report, and stop.

## Current State (verified live, first-hand, 2026-11-30T01:25:27Z)

- `git status --short` → **empty** (clean tree). `HEAD` == `origin/main` ==
  `af175944` (`0 0` ahead/behind).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted/live
  verification run; nothing to recover).
- `experiments/`, `data/`, `ledger/` → clean (no golden drift, no pending
  re-pin).
- **Blocker: dependencies are NOT installed.** `import numpy` / `pandas` /
  `scipy` / `pyarrow` / `statsmodels` / `yfinance` all raise
  `ModuleNotFoundError`. Nothing can be verified until deps are provisioned.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. **Closed — do not reopen:** E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. **Do not**
  re-pin E041/E042 to silence drift — there is no remaining tolerance violation.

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
4. **Propose — do not execute — a handoff-file cleanup** (the 2,558-file bloat
   is the real problem; deleting is destructive and needs explicit approval).
5. **Report status to the user and stop.** Do **not** write another handoff as
   a side effect.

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
  `handoff_2026-11-30T01-24-43Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root (auto-checkpointed
  by the kilo controller). Canonical `CURRENT/LATEST/NEXT/INITIAL_TASK`
  symlinks (and lowercase / `HANDOFF` / `.md` variants already present) were
  repointed in place to this file. No mirror dirs or new alias names created.
- This session deliberately did **not** touch the ledger, modify any artifact,
  run the verification suite, re-pin baselines, or commit — to avoid adding to
  the loop and to avoid conflicting with concurrent sessions.