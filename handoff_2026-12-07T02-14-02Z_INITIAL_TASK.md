# Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-07T11:50:59Z
**Status:** idle — no active task. Ready for the next work session.

## Context
- Working directory: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- Repo type: independent reproducible quantitative-strategy research (2014–2026 US equities, futures, macro).
- Research phase complete (E001–E043). Surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Git status: clean (no uncommitted changes observed at handoff time).

## Verification conventions (read AGENTS.md before running anything)
- Fast check: `SEED=42 bash scripts/check.sh` (or `make check`) — convention-robustness + template validation, seconds, offline.
- Quick verification: `SEED=42 python3 run_all_verification.py` (~8 min, 8 drivers).
- Extended: `SEED=42 python3 run_all_verification.py --extended` (~21 min).
- Full: `SEED=42 python3 run_all_verification.py --full` (~15 min).
- Always use `SEED=42`. `QUANT_RESEARCH_OFFLINE=1` during the suite.
- `experiments/*.json` are committed goldens; the suite overwrites and restores them — never leave a run half-finished. Recovery: `SEED=42 python3 run_all_verification.py --restore-only`.
- No separate linter; run `python3 -m py_compile` on changed Python files.
- Never commit unless explicitly asked.

## Suggested next steps
1. `git status` / `git diff` to confirm clean state.
2. `SEED=42 bash scripts/check.sh` to confirm conventions hold.
3. Pick up any open item from `ledger/RESEARCH_LEDGER.md` or issue tracker.
