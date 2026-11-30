# INITIAL TASK — Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T04:31:46Z
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — 0594d597daa786c1131cb6ef05c5f39966da30a3 (== origin/main)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean for `experiments/` and `data/` (no live verification run; `.verify_snapshot/` absent). Only uncommitted changes are `__pycache__/*.pyc` files (binary, no functional impact).

## Session Summary

- Responded to user request: *Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !*
- Verified repository state against live HEAD before writing: HEAD == origin/main (0594d597), working tree clean for canonical artifacts (`experiments/`, `data/`), no pending `.verify_snapshot/`.
- Supersedes all previous INITIAL_TASK handoffs (most recent prior: `handoff_2026-11-30T04-28-08Z_INITIAL_TASK.md`). This file is the authoritative initial-task message for the next session.
- Did **not** run verification, modify experiments, change baselines, or take any research action. No explicit user direction beyond the handoff request.

## Initial Task

**CLEAR INITIAL TASK:** *Leave a timestamped clear initial task message for the next agentic work session in a durable handoff.*

The next agentic work session must create its own timestamped durable handoff following the established pattern (`handoff_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md` at repo root, mirrored into `handoff/` and `.kilo/handoff/`, with the root + `.kilo/handoff/` convenience symlinks repointed) that leaves a clear initial task message for the session after it, with explicit guardrails and current state.

**Action required:** Wait for explicit user instructions before any research action. Do not re-run verification, modify experiments, or change baselines without explicit direction. The baseline is clean and recoverable. Do **not** invent new tasks, re-run verification "just to be sure", create additional handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift — all closed, artifacts reproduce 0 diffs).

## First Steps (verify state)

- `git log -1 --format="%H"` and `git status --short experiments/ data/` — confirm HEAD == origin/main and canonical artifacts unmodified.
- Confirm no `.verify_snapshot/` directory exists (no interrupted run to recover).
- Read `ledger/RESEARCH_LEDGER.md` for the surviving validated strategies and open items.
- Quick check: `SEED=42 bash scripts/check.sh` (or `make check`) before any change, to confirm goldens + data coverage + JSON guards are green.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — verification backs them up and restores them; never commit verification output or leave a run half-finished. Recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status (see `tests/test_portfolio_opt.py`, ledger E049/E050; exact KKT active-set enumeration, commit `72dc947`).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- CI workflow cannot be created by automated agents. Use local `make check/verify/verify-quick/verify-extended/verify-full`.
- Never re-pin artifacts to silence drift unless following the re-pinning process; the committed golden is the authoritative record.

## Handoff provenance

Supersedes previous INITIAL_TASK handoffs (most recent prior: `handoff_2026-11-30T04-28-08Z_INITIAL_TASK.md`). This file is the authoritative initial-task message for the next session.
Durable copies written to: repo root, `handoff/`, `.kilo/handoff/` (convenience symlinks repointed as applicable).

Handoff written by agent at 2026-11-30T04:31:46Z.
