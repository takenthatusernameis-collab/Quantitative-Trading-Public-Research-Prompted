# Durable Handoff — Initial Task

## Timestamp
Created: 2026-12-22T11:42:44Z

## Current Context
- Working directory: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- Repo is a git repo.
- Research phase complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Key conventions from `AGENTS.md`: use `SEED=42`, never commit verification output, restore goldens via `run_all_verification.py --restore-only`.

## Initial Task for Next Session
No explicit task was provided in this message. The next agentic session should:

1. Read `AGENTS.md` fully before running anything.
2. Ask the user what task they want performed (feature, bug fix, refactor, experiment, verification run, etc.).
3. Confirm intent before making changes or running long verification suites (`make verify-quick`, `make verify-extended`, `make verify-full`).
4. Run `python3 -m py_compile` on any changed files; use `make check` for convention-robustness checks.
5. Never commit unless explicitly asked.

## Verification Quick Reference
```
SEED=42 bash scripts/check.sh                        # convention-robustness check (~seconds)
SEED=42 python3 run_all_verification.py --skip-slow  # quick verification without slow steps
SEED=42 python3 run_all_verification.py --verify-extended  # extended (~8-21 min)
SEED=42 python3 run_all_verification.py --verify-full        # full (~15 min)
```

## Blockers / Open Questions
None.
