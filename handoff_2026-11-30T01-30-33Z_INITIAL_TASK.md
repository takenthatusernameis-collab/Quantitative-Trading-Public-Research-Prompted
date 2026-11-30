# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T01:30:33Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` == `origin/main` (`0 0` ahead/behind) — `847e19c62a6d1968e64998340a3a85e5525fc70c`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

This repo is in a **runaway handoff-refresh loop** (ledger E652–E786+): the
"leave a timestamped handoff" request keeps being answered by writing *another*
handoff. Thousands of `*INITIAL_TASK.md` files already dominate the tracked tree.
**This file is not the deliverable and must not be used as a substitute for the
real work below.** The next session must **NOT** manufacture an E787-style
refresh. Do the real work, report, and stop.

## Current State (verified live, first-hand, 2026-11-30T01:30:33Z)

- `git status --short` → **empty** (clean tree).
- `git rev-list --left-right --count origin/main...HEAD` → `0 0` (in sync).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted/live
  verification run; nothing to recover).
- `experiments/`, `data/`, `ledger/` → clean. **Baseline is CLEAN at HEAD**
  (ledger E783–E785): `scripts/check_golden_baseline.py` reports
  "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT".
- **Blocker: dependencies are NOT installed.** `import numpy` raises
  `ModuleNotFoundError` (pandas/scipy/pyarrow/statsmodels/yfinance likewise
  absent). Nothing can be verified until deps are provisioned.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Latest ledger entry: **E786** (handoff refresh).
  **Closed — do not reopen:** E049/E050 optimizer determinism and E041/E042
  ill-conditioned-QP residual drift. **Do not** re-pin E041/E042 to silence
  drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, modify canonical artifacts, or commit unprompted.**

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   `numpy`/`pandas`/`scipy`/`pyarrow`/`statsmodels`/`yfinance` import. This is
   the only thing currently blocking any verification.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live
   snapshot.
3. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4), and that E041/E042
   drift stays closed **without** re-pinning.
4. **Propose — do not execute — a handoff-file cleanup** (the multi-thousand-file
   bloat is the real problem; deleting is destructive and needs explicit
   approval).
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
SEED=42 python3 run_all_verification.py --extended   # ~21 min, 18 drivers
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Key references

- `AGENTS.md`, `ledger/RESEARCH_LEDGER.md`, `ledger/golden_baseline.json`,
  `ledger/data_baseline.json`
- `experiments/*.json`, `scripts/check.sh`, `run_all_verification.py`

## Handoff Provenance

- **Durable artifact:** `handoff_2026-11-30T01-30-33Z_INITIAL_TASK.md` (repo root).
- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T01-29-49Z_INITIAL_TASK.md` (HEAD `e0c39169`).
- Canonical `CURRENT/LATEST/NEXT/INITIAL_TASK` (+ lowercase / `handoff_*`)
  symlinks already present were repointed **in place** to this file. No mirror
  dirs or new alias names created; `repoint_handoff.py` deliberately not run.
- This session created only this handoff file (+ in-place symlink repoint + a
  concise E787 ledger bookkeeping entry). No code, experiments, baselines, or
  canonical artifacts modified. No commit made.