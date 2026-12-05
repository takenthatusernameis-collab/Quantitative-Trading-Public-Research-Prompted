# Durable Handoff — Initial Task Message

**Created:** 2026-12-05T15:59:35Z
**Session:** Agentic work session handoff
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch:** `main` (working tree clean apart from this handoff file; uncommitted)

## Task

Leave a timestamped clear initial task message for the next agentic work session in a durable handoff.

No further work instructions were provided beyond this handoff request.

## Status

Complete — this handoff file is the initial task message. No code changes were made; the repository is unmodified apart from this new handoff file (uncommitted).

## Context

This is a quantitative-strategy research repository (2014–2026 US equities, futures, macro data). Research phase complete (E001–E043); validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

Key commands:
- `SEED=42 bash scripts/check.sh` — convention robustness + template validation (~seconds, offline)
- `SEED=42 python3 run_all_verification.py --verify-quick` — quick full verification (~8 min)
- `make check`, `make verify`, `make verify-full` equivalents
- `SEED=42 python3 run_all_verification.py --restore-only` — recover goldens after an interrupted verification run

Baseline integrity: `experiments/*.json` are committed goldens never modified by verification. Never leave a verification run half-finished; restore if interrupted. Never re-pin goldens as a side effect of a run.

Git repo: yes. No commits unless explicitly asked. Run `python3 -m py_compile` on changed Python files (no separate linter configured).

## Conventions to respect (next session)

- Do not commit changes unless explicitly asked.
- `experiments/*.json` are canonical research artifacts — verification suite overwrites and restores them; never leave a verification run half-finished.
- Use `SEED=42` for reproducibility; `QUANT_RESEARCH_OFFLINE=1` for offline driver runs.
- See `AGENTS.md` for full project commands and conventions.
