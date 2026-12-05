# Durable Handoff — Initial Task Message

**Created:** 2026-12-05T16:01:40Z
**Session:** Agentic work session handoff
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch:** `main` @ `979dcf16` (working tree clean apart from this handoff file; uncommitted)

## Task

Leave a timestamped clear initial task message for the next agentic work session in a durable handoff.

No further work instructions were provided beyond this handoff request. The next session should treat this file as its starting brief and await additional user direction before making code changes.

## Status

Complete — this handoff file is the initial task message for the next session. No code changes were made; the repository is unmodified apart from this new handoff file (uncommitted).

## Context

This is an independent reproducible quantitative-strategy research repository (2014–2026 US equities, futures, and macro data). Research phase is complete (E001–E043); surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

Key commands:
- `SEED=42 bash scripts/check.sh` — convention robustness + template validation (~seconds, offline)
- `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min)
- `SEED=42 python3 run_all_verification.py --extended` — extended (~21 min, 18 more drivers)
- `SEED=42 python3 run_all_verification.py --full` — full (~15 min, E042 n_sim=50 + sensitivity grid)
- `make check`, `make verify`, `make verify-full` — local equivalents
- `SEED=42 python3 run_all_verification.py --restore-only` — recover goldens after an interrupted verification run

Baseline integrity: `experiments/*.json` are committed golden artifacts. The verification suite overwrites them while re-running drivers and restores them afterward — never leave a verification run half-finished. Never re-pin goldens as a side effect of a run; re-pinning requires a deliberate, ledger-recorded change. If `scripts/check.sh` reports a golden mismatch, fix it before committing.

## Conventions to respect (next session)

- Do not commit changes unless explicitly asked.
- `experiments/*.json` are canonical research artifacts — never modified by verification; restore if a run is interrupted.
- Use `SEED=42` for reproducibility; `QUANT_RESEARCH_OFFLINE=1` for offline driver runs.
- Data inputs must be committed and SHA-256 pinned (`ledger/data_baseline.json`); an unpinned input is a live, non-reproducible download.
- Run `python3 -m py_compile` on changed Python files (no separate linter configured).
- See `AGENTS.md` for full project commands and conventions.

## Handoff file convention

Durable handoffs live in the repo root as `handoff_<ISO-8601-UTC>_INITIAL_TASK.md` (hyphens in the timestamp). The `.handoff.md` symlink is updated to point at the newest handoff so the next session can find it via `.handoff.md`.
