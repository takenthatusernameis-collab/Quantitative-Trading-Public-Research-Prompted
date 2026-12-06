# Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-06T03:37:02Z
**Session:** previous agentic work session
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Task for next session

No specific task was defined in this initial message. The next agentic work session should:

1. Read `AGENTS.md` for project conventions, commands (`make check`, `make verify-quick`, etc.), and baseline integrity rules.
2. Confirm the working tree is clean before making changes: `git status` and `git diff`.
3. If asked to modify code, run `python3 -m py_compile` on changed files (no separate linter configured).
4. Never commit verification output or experiment goldens; use `run_all_verification.py --restore-only` if a verification run left the tree dirty.

## Key conventions

- `experiments/*.json` are canonical research artifacts — never overwrite/commit them as a side effect of verification.
- Use `SEED=42` for reproducibility.
- `data/` cache inputs are pinned in `ledger/data_baseline.json`; add inputs via `scripts/check_data_coverage.py --update`.
- CI gate workflow cannot be created by automated agents; template at `.github/workflow-templates/verification-gate.yml`.
