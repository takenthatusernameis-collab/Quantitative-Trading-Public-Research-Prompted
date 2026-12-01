# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-01T04:27:12Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `ddc40bbd` (== `origin/main`)

## Initial Task (run in order, then stop)

1. **Propose (do not execute) a handoff-file cleanup** — ~10.4k tracked handoff files + root symlinks dominate the tree; draft a removal plan for explicit approval. Do not run `scripts/repoint_handoff.py` or create mirror dirs.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
3. **Provision deps** — `python3 -m pip install -r requirements.txt`.
4. **Re-confirm clean baseline** — `check_golden_baseline.py` (107/107), `check_goldens_clean.py` (PASS), `check_data_coverage.py` (35 inputs).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh`.
6. **Real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min); expect 0 diffs, no re-pinning.
7. If clean, research is done (E001–E043); stop.
8. Only if user asks: new pre-registered experiment E044+.

## Do NOT

- Re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect.
- Commit unless explicitly asked. Do not leave a run half-finished.

## Key Constraints

- `experiments/*.json` are committed goldens; committed golden is authoritative.
- Always `SEED=42`. Close-to-close primary convention.
- Optimizer validates on problem constraints, not solver exit status.
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.

## Quick Start

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py --extended
SEED=42 python3 run_all_verification.py --restore-only
```

## Handoff Provenance

- Created at user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff").
- Supersedes `handoff_2026-12-01T03-30-38Z_INITIAL_TASK.md`.
- No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made.

*This handoff was created for the next agentic work session at 2026-12-01T04:27:12Z.*
