# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T16:40:31Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `f16f7e6c chore(kilo): checkpoint agent session`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: this same
"leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing real work. This file is **not**
the deliverable and must **not** be used as a substitute for real work.
The next session should **NOT** manufacture another refresh. Do the real
work, then stop.

## What THIS session actually did (first-hand, 2026-12-01T16:40:31Z)

Honored the explicit handoff request by writing this durable timestamped
handoff. Verified live state first-hand (git HEAD, working tree). No
ledger, artifact, golden, data, or commit changes made. `git status`
shows only `__pycache__/*.pyc` bytecode noise as modified; `experiments/`,
`data/`, `ledger/` are clean.

## Current State (verified live, first-hand, 2026-12-01T16:40:31Z)

- `git status --short` → only `__pycache__/*.pyc` bytecode noise modified;
  `experiments/`, `data/`, `ledger/` clean.
- `main` HEAD == `f16f7e6c` (checkpoint agent session commits).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted
  or live verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050
  optimizer determinism and E041/E042 ill-conditioned-QP residual drift.
  **Do not** re-pin E041/E042 to silence drift — there is no remaining
  tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Confirm no active verification run** — `.verify_snapshot/` must not
   exist. If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete
   a live snapshot.
2. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18
   extended drivers reproduce with 0 differences (numeric_tol=1e-4).
3. **Report status to the user and stop.** Do **not** write another
   handoff as a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification
  output or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit
  status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` /
  `ledger/data_baseline.json`, run `check_golden_baseline.py --update`,
  overwrite goldens, create `.github/workflows/` CI gates, or commit —
  unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # deps already provisioned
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
  `handoff_2026-12-01T14-13-27Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent
  agent sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`;
  this timestamped file is the durable record.
- This session wrote the handoff only — it deliberately did **not** touch
  the ledger, modify any artifact, or commit — to avoid adding to the loop
  and to avoid conflicting with concurrent sessions.
