# Agentic Handoff — Quantitative Trading Research

**Timestamp:** 2026-11-30T02:24:43Z
**Branch:** `main` (last commit `ad753c45` chore(kilo): checkpoint agent session)
**Session:** ses_dd5bb366effeT5wN4d0FTUrFZu (main, busy)

## Working tree state
Clean except for two untracked-modified `__pycache__/*.pyc` files:
- `scripts/__pycache__/check_golden_baseline.cpython-312.pyc`
- `src/__pycache__/cache_keys.cpython-312.pyc`

No source changes pending. Verification goldens under `experiments/` are intact and must not be committed/overwritten.

## Repo context
Quantitative-strategy research on 2014–2026 US equities/futures/macro. Research phase complete (E001–E043); validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key conventions (read AGENTS.md before acting)
- Always use `SEED=42`; never leave a verification run half-finished (restore via `run_all_verification.py --restore-only`).
- `experiments/*.json` are canonical goldens — verification overwrites then restores them; never commit verification output.
- Cache coverage invariant: every `data.download()` call site must have a pinned, git-tracked cache matching `ledger/data_baseline.json`; run suite with `QUANT_RESEARCH_OFFLINE=1`.
- Optimizer: `src/portfolio_opt.py` validates answers on problem constraints, never solver exit status (pins `tests/test_portfolio_opt.py`).
- Close-to-close is v1.2.3 primary convention; overnight decomposition reported alongside.

## Standard commands
```
SEED=42 bash scripts/check.sh          # convention robustness + template validation (~seconds)
SEED=42 python3 run_all_verification.py --skip-slow   # convention-only, skips slow batch/regression
SEED=42 python3 run_all_verification.py --verify-quick # 8 drivers, ~8 min
SEED=42 python3 run_all_verification.py --restore-only # recover goldens after interrupted run
```

## Initial task for next session
No specific task assigned yet. On resume, check `board_read` for peer updates, confirm working tree is clean (no stray `experiments/*.json` output from an interrupted run), then run `SEED=42 bash scripts/check.sh` to verify conventions are intact before taking new work.
