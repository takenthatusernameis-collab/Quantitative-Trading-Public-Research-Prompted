# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-04T17:14:57Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `cdd2e321` (`chore(kilo): checkpoint agent session`), in sync with `origin/main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and the handoff chain document a **runaway handoff-refresh loop**: the
"leave a timestamped handoff" request has been answered repeatedly by writing
*another* handoff instead of doing work. Evidence: multiple handoffs already
exist for **2026-12-04** within minutes of each other (17:08:31Z, 17:09:32Z,
17:11:55Z, 17:13:43Z, 17:13:59Z, and now this one). The prior handoff
(17:13:59Z) explicitly told the next session **not** to manufacture another
refresh; this request arrived <2 min later.

**Do NOT keep this loop alive.** This file is **not** the deliverable and must
**not** be used as a substitute for real work. The correct next action is to
**await explicit user instructions**, do real work only if asked, and **stop** —
do not write handoff N+1 as a side effect.

## Current state (verified live, first-hand, 2026-12-04T17:14:57Z)

- `git status --short --branch` → `main...origin/main` (in sync); working tree
  clean (only non-canonical `__pycache__/*.pyc` bytecode may recompile — ignore).
- `experiments/`, `ledger/`, `data/` → **clean** (no canonical artifact changed).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or live
  verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism (exact KKT active-set enumeration) and E041/E042 ill-conditioned-QP
  residual drift (~1-ulp, ~1e-05). **Do not** re-pin E041/E042 to silence drift —
  there is no remaining tolerance violation.

## Initial task for the next session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
pre-registered gates/outcomes, run verification unprompted, or modify
golden/baseline artifacts without explicit direction.**

Outstanding verified work (small and concrete), only if asked:

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live
   snapshot.
2. **Provision dependencies (if missing)** — `pip install -r requirements.txt`;
   confirm numpy/pandas/scipy importable.
3. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4). Overwrites
   `experiments/` while running and restores goldens afterward; never leave it
   half-finished.
4. **Report status to the user and stop.** Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`, where `<pinned-commit>`
  is the last one whose SHA-256 matches `ledger/golden_baseline.json`).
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
SEED=42 python3 run_all_verification.py --extended   # ~21 min, restores goldens
```

## Handoff provenance

- **Supersedes (most recent prior handoff):** `handoff_2026-12-04T17-13-59Z_INITIAL_TASK.md`
  (and the other 2026-12-04 handoffs listed above).
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session created this durable handoff only. No code, experiments, ledgers,
  baselines, or canonical artifacts were modified.

(End of file)