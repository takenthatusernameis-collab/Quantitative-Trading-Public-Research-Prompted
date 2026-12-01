# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T16:41:11Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` @ `4fd42edd` (chore(kilo): checkpoint agent session)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Git status:** clean except `__pycache__/*.pyc` (build artifacts, ignorable)

## Loop warning (read first)

Prior handoffs document a runaway handoff-refresh loop: the "leave a timestamped handoff"
request has repeatedly been answered by writing another handoff instead of doing real work.
This file is **not** the deliverable and must not substitute for real work. The next session
should NOT manufacture another refresh; do real work (if directed), then stop.

## Current State

- Research phase complete (E001–E043); dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed, do not reopen: E049/E050 optimizer determinism, E041/E042 ill-conditioned-QP drift.
- `experiments/*.json` are committed goldens; never commit verification output.
- Baseline integrity is enforced by `scripts/check.sh` (`check_goldens_clean`, `check_golden_baseline`)
  and `scripts/check_data_coverage.py` (offline cache coverage invariant).

## Initial Task for Next Session

**Default: await explicit user instructions.** Do not invent experiments, change gates/outcomes,
or modify canonical artifacts unprompted. If asked, run `SEED=42 bash scripts/check.sh` (fast
offline guards) and report status. Do not write another handoff as a side effect.
