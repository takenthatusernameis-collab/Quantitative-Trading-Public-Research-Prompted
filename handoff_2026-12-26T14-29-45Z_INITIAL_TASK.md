# Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-26T14:32:19Z
**Branch:** default (git repo)
**Status:** idle — no active task. Ready for the next session.

## Repo conventions (from AGENTS.md)
- Python 3 research repo, no separate linter. Verify changed files with `python3 -m py_compile <file>`.
- `experiments/*.json` are canonical golden artifacts; verification runs overwrite and restore them — never leave a verification run half-finished, never commit verification output.
- Use `SEED=42` for reproducibility. Cache parquet in `data/`; unpinned inputs = live network download (fails under `QUANT_RESEARCH_OFFLINE=1`).
- `scripts/check.sh` runs convention checks + golden baseline + data coverage checks.
- Do **not** commit unless explicitly asked.

## Quick start commands
- `SEED=42 bash scripts/check.sh` — convention-robustness check (~seconds)
- `SEED=42 python3 run_all_verification.py --skip-slow` — quick verification
- `SEED=42 python3 src/batch_run.py --universe large_liquid` — individual driver
- `SEED=42 python3 src/validate.py --universe large_liquid` — validate

## Next task (initial)
No task assigned yet. The next session should pick up from the AGENTS.md research ledger (`ledger/RESEARCH_LEDGER.md`) or an open issue/PR.

**Immediate suggested first step:** run `SEED=42 bash scripts/check.sh` to confirm the tree is clean before starting any new work.
