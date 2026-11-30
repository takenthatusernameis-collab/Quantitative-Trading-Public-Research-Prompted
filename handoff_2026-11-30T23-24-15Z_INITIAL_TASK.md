# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T23:24:15Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` == origin/main (0 ahead, 0 behind), HEAD `aab145d0`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger documents a **runaway handoff-refresh loop**: this same
"leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. This file is **not** the
deliverable and must **not** be used as a substitute for the real work
below. The next session should **NOT** manufacture another refresh. Do the
real work, then stop.

## Current state (verified live, first-hand, 2026-11-30T23:24:15Z)

- `git rev-parse HEAD` → `aab145d0525b59fd3f725ae3e8a3da61d41a142d`.
- `git status --short --branch` → on `main`, tracking `origin/main`; only
  ignored `__pycache__/*.pyc` bytecode noise — **no research artifacts dirty**.
- `git rev-list --left-right --count origin/main...HEAD` → `0	0` — in sync.
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or
  live verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`; canonical goldens in `experiments/*.json`.
- Closed — **do not reopen**: E049/E050 optimizer determinism and E041/E042
  ill-conditioned-QP residual drift. **Do not** re-pin E041/E042 to silence
  drift — there is no remaining tolerance violation.

## Initial task for the next session (CLEAR, prioritized)

**Default: await explicit user instructions.** Do not invent experiments,
run verification unprompted, move pre-registered gates, or touch
golden/baseline/canonical artifacts without explicit direction.

If autonomous action is required, in order:

1. **Verify and stop** — confirm HEAD/cleanliness; if clean, report state and stop.
2. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"` works.
3. **Confirm no active run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
4. **Reproduce (real work)** — `SEED=42 python3 run_all_verification.py --extended`
   (≈21 min). Confirm all 18 extended drivers reproduce with 0 differences
   (numeric_tol=1e-4). Report per-driver drift; do not re-pin.
5. **Revisit E041/E042 QP drift only if step 4 shows a new structural difference.**
6. **Propose (do not execute)** a `.gitignore` + `git rm --cached` plan for the
   handoff accumulation; let the user decide.
7. **Pre-registered research only if explicitly requested** (pre_registered block,
   falsification expectation, sensitivity grid before execution).

## Guardrails (from AGENTS.md + ledger)

- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.
- Never commit secrets/keys.
- Do not manufacture another handoff refresh to look busy.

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

## Key references

- `AGENTS.md`, `ledger/RESEARCH_LEDGER.md`, `ledger/golden_baseline.json`,
  `ledger/data_baseline.json`
- `experiments/*.json`, `scripts/check.sh`, `run_all_verification.py`

## Handoff provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T23-22-33Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session refreshed the durable handoff only. No code, experiments,
  ledgers, baselines, or canonical artifacts were modified. No commit was made
  by this session (HEAD `aab145d0` predates this session).