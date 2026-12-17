# Handoff — Initial Task

**Session time:** 2026-12-17T22:59:05Z
**Repo:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch:** default (git repo)

## Summary of this session

No code task was assigned. The only work performed was writing this durable handoff file for the next agentic session.

## Context

- Quantitative-strategy research repo on 2014–2026 US equities, futures, macro data.
- Research phase complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Canonical research artifacts: `experiments/*.json` (committed goldens). Verification re-runs drivers then restores them — never leave a verification run half-finished.
- Key conventions (read `AGENTS.md` before running anything):
  - Always use `SEED=42`.
  - `SEED=42 bash scripts/check.sh` — fast convention-robustness check (~seconds, offline).
  - `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min).
  - `python3 -m py_compile` on changed Python files (no separate linter).
- Data cache under `data/` (gitignored except pinned 2026-10-12 / 2026-10-11 vintages). Offline mode: `QUANT_RESEARCH_OFFLINE=1`.
- `cvxpy`/`cvxopt` optional; portfolio optimizer falls back to `scipy.optimize`.

## Pending task

None specified. Next session should await a concrete task from the user.

## Files to be aware of

- `AGENTS.md` — project commands & conventions (read before running the suite).
- `scripts/check.sh` — convention check entry point.
- `run_all_verification.py` — verification suite.
- `.handoff.md`, `.handoff/` — additional handoff material at repo root.
