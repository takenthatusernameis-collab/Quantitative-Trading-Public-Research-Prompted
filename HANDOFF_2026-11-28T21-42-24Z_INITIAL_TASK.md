# Handoff — Quantitative Trading Public Research

Created: 2026-11-29T01:55:25Z

## Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Next agentic work session task
Reproduce and verify the committed experiment drivers, then confirm golden-file integrity before any commit.

## Commands to run (in order, all with `SEED=42`)
1. `bash scripts/check.sh` — fast convention-robustness check + template validation (~seconds, offline)
2. `python3 run_all_verification.py --skip-slow` — re-run drivers, validate, convention-only, skips slow batch/regression steps
3. `python3 -m py_compile src/*.py experiments/*.py` — compile check on changed Python files

## Key constraints
- `experiments/*.json` are canonical research artifacts. Verification overwrites them while re-running drivers and restores them afterwards — **never leave a verification run half-finished**.
- Do not commit verification output. If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- Do **not** re-pin goldens as a side effect of running verification; re-pinning requires ledger documentation first.
- Run offline where possible: `QUANT_RESEARCH_OFFLINE=1` for driver re-execution; missing cache entries fail hard.
- No separate linter configured; use `python3 -m py_compile`.

## Git state
Clean working tree assumed at handoff time. Do not commit unless explicitly asked.
