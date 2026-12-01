# Agentic Handoff — Initial Task

**Created:** 2026-12-01T13:03:39Z
**Session:** previous agentic work session
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Open task

None assigned yet. The next agentic work session should:

1. Read `AGENTS.md` (project commands, conventions, verification gates) before running anything.
2. Pick up the first item from the project's backlog / open issues, or run the convention-robustness check:
   ```bash
   SEED=42 bash scripts/check.sh
   # or
   make check
   ```
3. If running experiment verification, never leave a verification run half-finished. Restore goldens afterward:
   ```bash
   SEED=42 python3 run_all_verification.py --restore-only
   ```

## Key constraints

- Never commit unless explicitly asked.
- Always use `SEED=42`.
- `experiments/*.json` are canonical artifacts; verification overwrites and restores them.
- `data/` cache inputs are git-tracked and pinned in `ledger/data_baseline.json`; unpinned inputs = live network download (offline mode `QUANT_RESEARCH_OFFLINE=1` fails hard).
- No separate linter; use `python3 -m py_compile` on changed files.
- Do not add comments to code unless asked.

## Project summary

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
