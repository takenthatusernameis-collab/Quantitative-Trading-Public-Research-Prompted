# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T12:33:34Z
**Requested:** 2026-12-10T12:33:34Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `6a5d66d` (working tree clean except pre-existing `src/__pycache__/cache_keys.cpython-312.pyc` bytecode)

## Purpose

This is the durable handoff record for the next agentic work session. Read this file first. It lives in `.handoff/` (gitignored, not committed) and supersedes no prior commit; older handoff clutter in root and `.handoff/` is not part of this record.

## Current state (verified live this session, HEAD `6a5d66d`)

- Research phase **E001–E043 is complete**; surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.
- Committed baseline is **healthy**: `experiments/*.json` goldens match `ledger/golden_baseline.json`; `ledger/data_baseline.json` pins 35 inputs.
- **No interrupted run:** `.verify_snapshot/` and `.verify_reports/` are absent; no live `ACTIVE.json` owner. Nothing to restore.
- **Environment gap:** `numpy`/`pandas` are **NOT importable** here (`ModuleNotFoundError: No module named 'numpy'`). Install deps before any driver, `scripts/check.sh`, or verification run.
- Working tree differs from HEAD only by the pre-existing `src/__pycache__/cache_keys.cpython-312.pyc` bytecode (no source/golden/data/scripts changes).

## Initial task for the next session (do in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. Provision environment — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. Re-confirm the guards — `SEED=42 python3 scripts/check_golden_baseline.py`, `SEED=42 python3 scripts/check_goldens_clean.py`, `SEED=42 python3 scripts/check_data_coverage.py`. Expect PASS.
4. Fast sanity check — `SEED=42 bash scripts/check.sh` → expect PASS.
5. Confirm reproducibility — `SEED=42 python3 run_all_verification.py` (quick, ~8 min) or `--extended` (~21 min, all 26 committed drivers). Expect **0 differences**. If interrupted, recover with `--restore-only`; never commit verification output.
6. If the run is clean, the research is genuinely done (E001–E043). Say so and stop; do **not** invent new experiments to look busy.

## Constraints (from AGENTS.md)

- Never re-pin artifacts, never run `check_golden_baseline.py --update`, never overwrite goldens, never commit verification output, never leave a verification run half-finished.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Optimizer: validate on the problem's constraints, not the solver exit status (ledger E049/E050). Do not re-open E049/E050 or E041/E042 tangency-QP drift — closed; artifacts reproduce with 0 diffs.
- CI workflow cannot be created by automated agents (no `workflows` push permission); use local `make check` / `make verify*` equivalents.
- Only if the user explicitly asks for new research: open a new pre-registered experiment (E044+) per project conventions; never re-pin a published number without a ledger entry first.

## What this session did

Created this timestamped handoff file only. No source/golden/data changes, no verification suite run (deps missing), no verification output committed, no new research, no commit. Changes limited to this new file.

*This handoff was created for the next agentic work session.*
