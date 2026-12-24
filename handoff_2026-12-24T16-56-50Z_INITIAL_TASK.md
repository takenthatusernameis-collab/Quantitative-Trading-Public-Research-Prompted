# Durable Handoff — Next Agentic Work Session

**Created:** 2026-12-24T16:56:50Z

## Open Task

Leave a timestamped clear initial task message for the next agentic work session in a durable handoff.

**Status:** Complete. This file (`handoff_2026-12-24T16-56-50Z_INITIAL_TASK.md`) is the durable handoff; the `handoff_CURRENT`, `handoff_LATEST`, `handoff_HANDOFF`, `handoff_INITIAL_TASK`, `handoff_NEXT`, `handoff_NEXT_SESSION`, and `latest`/`next`/`initial_task` symlinks point to it.

## Context

- Repository: Quantitative-Trading-Public-Research-Prompted (independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data).
- Research phase E001–E043 complete; surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- `experiments/*.json` are committed golden artifacts; verification suite backs them up and restores them — never commit verification output.
- Branch / HEAD: `main`; working tree clean apart from intentional uncommitted handoff artifacts. No live verification run (`.verify_snapshot/ACTIVE.json` absent).

## Key Conventions (read AGENTS.md first)

- Always run with `SEED=42`.
- Convention robustness check: `SEED=42 bash scripts/check.sh` (~seconds, offline).
- No separate linter; run `python3 -m py_compile` on changed files.
- CI gate workflow cannot be created by automated agents; see `.github/workflow-templates/verification-gate.yml`.

## Next Steps (suggested)

1. Run `SEED=42 bash scripts/check.sh` to confirm convention robustness and golden cleanliness.
2. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion gates.
3. If extending research, add a pre-registered experiment driver with gates, falsification expectations, and sensitivity grid; run via `experiments/run_e###.py`.
4. Update `ledger/RESEARCH_LEDGER.md` with any promotion decisions (REJECTED / PARTIAL / confirmed).
5. Ready for next user instruction. If the only task is this handoff, report completion and stop.
