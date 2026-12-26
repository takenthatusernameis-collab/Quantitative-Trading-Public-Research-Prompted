# Durable Handoff — Initial Task Message

## Timestamp
2026-12-26T07:34:37Z

## Working Directory
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Task
Leave a timestamped clear initial task message for the next agentic work session in a durable handoff.

## Status
COMPLETE — this file is the handoff record.

## Notes for Next Session
- This is a quantitative-strategy research repo (2014–2026 US equities, futures, macro).
- Research phase complete (E001–E043). Validated strategies in `ledger/RESEARCH_LEDGER.md`.
- Never leave a verification run half-finished; `experiments/*.json` are canonical and must be restored via `run_all_verification.py --restore-only` if interrupted.
- Local checks: `SEED=42 bash scripts/check.sh` (fast), `SEED=42 python3 run_all_verification.py --verify-quick` (full).
- Cache/data coverage invariant: pinned inputs in `data/` must match `ledger/data_baseline.json`; add inputs via `scripts/check_data_coverage.py --update`.
- Golden baseline pinned in `ledger/golden_baseline.json`; re-pin only via `scripts/check_golden_baseline.py --update` after deliberate code changes recorded in the ledger.
- No separate linter; validate changed Python with `python3 -m py_compile`.
