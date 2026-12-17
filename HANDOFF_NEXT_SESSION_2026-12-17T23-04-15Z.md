# Agentic Handoff

**Created:** 2026-12-17T23:08:04Z
**Repo:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Status
No explicit task from the user. This is an empty handoff seed: the next session should wait for a concrete instruction before making changes.

## Project conventions (AGENTS.md)
- Python 3 research repo; core scripts/drivers checked via `python3 -m py_compile`. No separate linter.
- Do NOT commit verification output. `experiments/*.json` are canonical goldens; verification backs them up and restores them.
- Always run with `SEED=42`. Offline mode: `QUANT_RESEARCH_OFFLINE=1`.
- Baseline integrity: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` must not fail on tracked `experiments/` artifacts.
- Common commands:
  - `SEED=42 bash scripts/check.sh` (or `make check`)
  - `SEED=42 python3 run_all_verification.py --quick`
  - `SEED=42 python3 -m py_compile <changed file>`

## Pending next steps
None. Awaiting user task.
