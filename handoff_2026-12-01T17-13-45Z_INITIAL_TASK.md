# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T17-13-45Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `ec8cb88282197b1d75db2626ab8217cf9eaed040`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Loop warning (do not skip)

Prior sessions repeatedly answered "leave a timestamped handoff" by writing
another handoff instead of doing work. This file is **not** the deliverable.
The next session must **not** manufacture another refresh — do real work, then
stop. Do not re-pin goldens or modify canonical artifacts unprompted.

## Current State (verified live, first-hand, 2026-12-01T17-13-45Z)

- `git status --short` → only `__pycache__/*.pyc` bytecode noise; no
  tracked source/artifact/ledger changes.
- `main` HEAD `ec8cb882` (checkpoint commit over `81691a01`).
- `.verify_snapshot/` and `.verify_reports/` → absent (no interrupted/live
  run; nothing to recover).
- Research phase complete (E001–E043); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed: E049/E050 optimizer determinism and
  E041/E042 ill-conditioned-QP residual drift. Do not re-pin E041/E042.
- Dependencies installed (numpy 2.5.4, pandas 3.0.6, scipy 1.18.1,
  pyarrow 26.0.0, statsmodels 0.15.0, yfinance 1.7.0). Fast check
  `SEED=42 bash scripts/check.sh` → `ALL VERIFICATIONS PASSED`.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work:

1. Confirm no active verification run (`.verify_snapshot/` absent); if a
   live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`.
2. Run extended reproduction:
   `SEED=42 python3 run_all_verification.py --extended` (≈21 min) and
   confirm all 18 extended drivers reproduce with 0 differences
   (numeric_tol=1e-4).
3. Report status to the user and stop. Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification
  output or leave a run half-finished. Recover with `--restore-only`.
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention.
- Optimizer: validate on problem constraints, not solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do not re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless explicitly asked.

## Handoff Provenance

- **Supersedes:** `handoff_2026-12-01T14-05-59Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_CURRENT.md` / `handoff_LATEST.md`; this
  timestamped file is the durable record.
- This session recorded state only — no ledger, artifact, golden, or commit
  changes.
`