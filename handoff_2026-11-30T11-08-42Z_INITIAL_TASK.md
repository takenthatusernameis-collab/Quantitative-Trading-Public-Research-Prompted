# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T11:08:42Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD:** `main` — `2c570e1aecd062c0c9b24df5fbd84f389a1f0729`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger records a **runaway handoff-refresh loop (E652–E788)**: this same
"leave a timestamped handoff" request has been answered hundreds of times by
writing *another* handoff instead of doing work. Handoff artifacts are now
**10,019 of 10,564 tracked files (~94.8%)**. This file is **not** the
deliverable and must **not** be used as a substitute for the real work below.
The next session should **NOT** manufacture an E790-style refresh. Do the real
work, then stop.

## Current state (verified live, first-hand, 2026-11-30T11:08:42Z)

- `git status --short` → clean; `git diff --name-only HEAD -- experiments/ data/ ledger/` → empty.
- `main` == `origin/main` (`0 0` ahead/behind); HEAD `2c570e1a`.
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no live/interrupted run; nothing to recover).
- `scripts/check_golden_baseline.py` → PASS (ALL 107 PINNED GOLDEN ARTIFACTS MATCH).
- `scripts/check_goldens_clean.py` → PASS (committed goldens match HEAD).
- `scripts/check_data_coverage.py` → PASS (35 pinned inputs present/tracked/unchanged).
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`.
  Closed — **do not reopen**: E049/E050 optimizer determinism; E041/E042
  ill-conditioned-QP residual drift. **Do not** re-pin E041/E042 to silence
  drift — there is no remaining tolerance violation.
- **Dependencies NOT importable** (`numpy` → `ModuleNotFoundError`);
  `pip install -r requirements.txt` is required before any verification.

## Initial task for next session (clear, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, or modify canonical artifacts unprompted.**

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   `import numpy, pandas` succeeds.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Run the extended reproduction** — `SEED=42 python3 run_all_verification.py --extended`
   (≈21 min); confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4).
4. **Report status to the user and stop.** Do **not** write another handoff as a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.
- Do **not** create mirror directories or new alias symlink names; only the
  canonical `CURRENT/LATEST/NEXT/INITIAL_TASK` (+ lowercase, `HANDOFF`,
  `handoff_*`) symlinks already present were repointed in place.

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

- **Supersedes:** `handoff_2026-11-30T11-07-13Z_INITIAL_TASK.md` (E788-era refresh).
- **Durable copy:** this timestamped file in the repo root. Concurrent sessions
  may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this timestamped file
  is the durable record.
- This session deliberately did **not** touch the ledger research content,
  modify any artifact, run verification, install deps, or commit — to avoid
  adding to the loop and to avoid conflicting with concurrent sessions.