# Agent Handoff — 2026-11-29T22:12:32Z

## Initial Task
Start of a new agentic work session. No specific task assigned yet. Await user instructions.

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Verification
- Run `make check` (SEED=42) before any changes.
- Goldens in `experiments/*.json` are canonical; never commit verification output.

## Critical Invariants
1. Never leave verification half-finished.
2. Never commit verification output.
3. Never re-pin goldens to silence tolerance violations.
4. Cache coverage enforced by `scripts/check_data_coverage.py`.
