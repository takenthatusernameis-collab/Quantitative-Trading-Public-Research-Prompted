# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T14:19:54Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `897cd6ffd542c21865ef0bf25615ce454689d5b5` (== `origin/main`)

> Every fact below was re-verified live this session at `2026-12-10T14:19:54Z` against HEAD `897cd6ffd542c21865ef0bf25615ce454689d5b5` using the stdlib-only guard scripts — not copied from older handoffs.

## TL;DR — state is GOOD; no repair or invention needed

The baseline is healthy and the research phase (E001–E043) is genuinely complete.
**The next session's job is to confirm reproducibility, not to repair state or invent work.**

## Verified state (2026-12-10T14:19:54Z, HEAD 897cd6ffd542c21865ef0bf25615ce454689d5b5)

- **Branch** `main`, HEAD `897cd6ffd542c21865ef0bf25615ce454689d5b5` == `origin/main`.
- **No interrupted run** — `.verify_snapshot/` absent; no live `ACTIVE.json` owner.
- **Working tree:** only `src/__pycache__/cache_keys.cpython-312.pyc` modified (build artifact; ignore).

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens,
or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh` → expect PASS.
4. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py` (quick, ~8 min) or `--extended` (~21 min). Expect **0 differences**.
5. **If the run is clean, the research is genuinely done (E001–E043).** Say so and stop.
6. **Propose (do not execute) a handoff-file cleanup** of the `handoff_*`/`HANDOFF_*` clutter. Do **not** run deletions unreviewed.
7. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py
SEED=42 python3 run_all_verification.py --extended
SEED=42 python3 run_all_verification.py --restore-only
```

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for the
next agentic work session in a durable handoff"). This file is the timestamped record.
Baseline state is **healthy**. No golden/data baseline re-pinned, no verification suite run,
no verification output committed, no new research performed, no commit made.

*This handoff was created for the next agentic work session.*
