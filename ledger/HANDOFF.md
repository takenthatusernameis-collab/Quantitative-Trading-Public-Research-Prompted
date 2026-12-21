# Durable Handoff — Next Agentic Work Session

**Created:** 2026-12-21T17:30:38Z
**Repo:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch:** (check `git status`)

## Current state
- Research phase complete (E001–E043); validated strategies in `ledger/RESEARCH_LEDGER.md`.
- `experiments/*.json` are canonical committed golden artifacts — never commit verification output.
- Cache/data inputs must be pinned per `ledger/data_baseline.json`; run offline with `QUANT_RESEARCH_OFFLINE=1`.

## Recommended first task
Run `SEED=42 bash scripts/check.sh` (convention + template validation, offline, seconds). If green, proceed with `make verify-quick` (~8 min). Restore goldens first if a prior run was interrupted (`SEED=42 python3 run_all_verification.py --restore-only`).

## Key conventions
- Seed `SEED=42`; close-to-close is the v1.2.3 primary convention.
- No separate linter; `python3 -m py_compile` changed files.
- Do not re-pin goldens as a side effect of verification.
