# Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-18T19:32:58Z
**Status:** Initial task message — awaiting execution

## Project context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`. Canonical research artifacts live in `experiments/*.json`.

## Current task
Leave a timestamped clear initial task message for the next agentic work session in a durable handoff. **(This message.)**

No code change was requested beyond this handoff file.

## Immediate next steps for the next session
1. Do NOT commit anything unless explicitly asked.
2. Run `python3 -m py_compile` on any changed Python files.
3. If running verification: `SEED=42 bash scripts/check.sh` (fast) or `SEED=42 python3 run_all_verification.py` (full). Restoration via `--restore-only` if interrupted.
4. Never leave `run_all_verification.py` half-finished; it overwrites then restores `experiments/*.json`.

## Key conventions (from AGENTS.md)
- `experiments/*.json` are canonical artifacts; verification backs them up and restores them.
- `data.download()` call sites must be pinned via `scripts/check_data_coverage.py --update` (cache coverage invariant).
- Replacing an experiment artifact requires re-pinning via `python3 scripts/check_golden_baseline.py --update`.
- CI gate `.github/workflows/verification-gate.yml` cannot be created by automated agents; template at `.github/workflow-templates/verification-gate.yml`.

## No open blockers
None. This is a clean initial handoff.
