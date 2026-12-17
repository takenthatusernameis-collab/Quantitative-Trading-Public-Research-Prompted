# Durable Handoff — Agentic Work Session

**Created:** 2026-12-17T20:29:17Z

## Task for next session

No new task assigned. The next session should:

1. Confirm the workspace is clean: `git status`
2. Verify Python compiles on any changed files: `python3 -m py_compile <changed files>`
3. Run the convention-only check if code was touched: `SEED=42 bash scripts/check.sh` (or `make check`)
4. Do NOT leave verification runs half-finished; restore goldens via `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
5. Do NOT commit verification output or captured `experiments/*.json` artifacts.

## Notes

- Repo: Quantitative-Trading-Public-Research-Prompted
- Root: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
- Canonical artifacts: `experiments/*.json` (committed goldens, never modified by verification)
- Lint: no separate linter; use `python3 -m py_compile` on changed files
