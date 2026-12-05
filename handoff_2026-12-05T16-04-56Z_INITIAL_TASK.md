# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-05T16:04:56Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` (verify live with `git rev-parse HEAD` / `git status`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Loop warning (do not skip)

The ledger and handoff chain document a runaway handoff-refresh loop: the
"leave a timestamped handoff" request has been answered repeatedly by writing
another handoff instead of doing work. This file is **not** the deliverable and
must **not** substitute for real work. The next session should **NOT**
manufacture another refresh unless explicitly asked. Do the real work, then stop.

This handoff was written only because the user explicitly requested it in this
session. It is a durable record, not a task to be re-triggered.

## Current state (as of 2026-12-05T16:04:56Z)

- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`.
- Closed — do not reopen: E049/E050 optimizer determinism (exact KKT
  active-set enumeration) and E041/E042 ill-conditioned-QP residual drift
  (~1-ulp, ~1e-05). Do not re-pin E041/E042 to silence drift.
- `experiments/*.json` are committed goldens; never commit verification output.

## Initial task for the next session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
pre-registered gates/outcomes, run verification unprompted, or modify
golden/baseline artifacts without explicit direction.**

If asked, only:

1. Provision dependencies — `pip install -r requirements.txt`; confirm imports.
2. Confirm no active verification run — `.verify_snapshot/` must not exist.
3. Run extended reproduction — `SEED=42 python3 run_all_verification.py --extended`.
4. Report status and stop. Do not write another handoff as a side effect.

## Guardrails

- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Optimizer: validate on problem constraints, not solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do not re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless explicitly asked.

## Handoff provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-12-05T00-02-09Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint the `handoff_*` / `initial_task*` symlinks; this
  timestamped file is the durable record.
- This session created this durable handoff only. No code, experiments,
  ledgers, baselines, or canonical artifacts were modified.

(End of file)
