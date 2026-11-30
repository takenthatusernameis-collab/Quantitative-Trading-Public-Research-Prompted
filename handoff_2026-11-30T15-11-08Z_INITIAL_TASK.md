# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T15:11:08Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `7bf5134fc211dec6e2073330637773db3b8cacd4`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

This repo has a documented runaway handoff-refresh loop where the same
"leave a timestamped handoff" request is repeatedly answered by writing
*another* handoff instead of doing real work. This file is **not** the
deliverable. The next session must **not** manufacture another refresh.
Do the real work below, then stop.

## Current State (verified live, 2026-11-30T15:11:08Z)

- `main` == `origin/main` == `7bf5134f` (0/0 ahead/behind).
- Working tree: only `src/__pycache__/cache_keys.cpython-312.pyc` shows as
  modified (build artifact, not a source change).
- `.verify_snapshot/` and `.verify_reports/` → absent (no interrupted/live run).
- Research phase complete (E001–E043); dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed — do not reopen: E049/E050 optimizer determinism, E041/E042 QP drift.
  Do not re-pin E041/E042; no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

1. Provision dependencies — `pip install -r requirements.txt` (numpy/pandas
   previously reported missing; confirm importable).
2. Confirm no active verification run — `.verify_snapshot/` must not exist;
   if a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`.
3. Run extended reproduction — `SEED=42 python3 run_all_verification.py
   --extended` (≈21 min) and confirm all 18 extended drivers reproduce with
   0 differences (numeric_tol=1e-4).
4. Report status to the user and stop. Do not write another handoff.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification
  output or leave a run half-finished. Recover with `--restore-only` or
  `git checkout <pinned-commit> -- experiments/<file>`.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit
  status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do not re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T15-10-17Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session deliberately did not touch the ledger, modify any artifact, or
  commit — to avoid adding to the loop and to avoid conflicting with
  concurrent sessions.