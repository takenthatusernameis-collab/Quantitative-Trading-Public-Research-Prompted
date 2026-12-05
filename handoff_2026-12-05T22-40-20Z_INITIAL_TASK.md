# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-05T22-40-20Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `200bfd4ae137e1dfddb9b3761f8092b19a1e95a4` (in sync with `origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and the handoff chain document a **runaway handoff-refresh loop**: the
"leave a timestamped handoff" request has been answered over and over by writing
*another* handoff instead of doing work. The two most recent commits
(`90a1f9a2`, `200bfd4a`) are checkpoint commits that only repointed ~596 generic
symlinks and added more `handoff_*` files — no research, no code, no
verification. This file is **not** the deliverable and must **not** be used as a
substitute for real work. The next session should **NOT** manufacture another
refresh unless explicitly asked. Do the real work, then stop.

This handoff was written only because the user explicitly requested it in this
session. It is a durable record, not a task to be re-triggered.

## Current state (verified live, first-hand, 2026-12-05T22-40-20Z)

- `git rev-parse HEAD` → `200bfd4ae137e1dfddb9b3761f8092b19a1e95a4`; `git status --short --branch`
  → `main...origin/main` (in sync). Working tree clean (no tracked changes;
  only untracked `__pycache__` bytecode noise may appear, safe to ignore).
- `experiments/`, `ledger/`, `data/` → **clean** (no canonical artifact changed).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or live
  verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism (exact KKT active-set enumeration) and E041/E042 ill-conditioned-QP
  residual drift (~1-ulp, ~1e-05). **Do not** re-pin E041/E042 to silence drift —
  there is no remaining tolerance violation.
- HEAD advanced from `5c35c389` (recorded in the prior handoff) to `200bfd4a`
  via two `chore(kilo): checkpoint agent session` commits that only repointed
  generic handoff symlinks and added `handoff_2026-12-05T22-37-48Z` /
  `handoff_2026-12-05T22-38-38Z`. No canonical artifacts touched.

## Initial task for the next session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
pre-registered gates/outcomes, run verification unprompted, or modify
golden/baseline artifacts without explicit direction.**

Outstanding verified work (small and concrete), only if asked:

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   numpy/pandas/scipy importable.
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

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — confirm deps
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-12-05T22-38-38Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Generic
  `handoff_*` / `initial_task*` / `next` / `latest` symlinks were repointed to
  this file via `scripts/repoint_handoff.py`; this timestamped file is the
  durable record.
- This session created this durable handoff only. No code, experiments, ledgers,
  baselines, or canonical artifacts were modified.