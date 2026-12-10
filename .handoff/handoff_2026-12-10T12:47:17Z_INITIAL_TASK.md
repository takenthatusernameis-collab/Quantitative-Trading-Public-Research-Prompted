# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T12:47:17Z
**Requested:** 2026-12-10T12:41:48Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `b5de495c` (working tree clean except pre-existing `src/__pycache__/cache_keys.cpython-312.pyc` bytecode)

> Read this file first. It is the canonical handoff: the root `.handoff.md` and standard pointer
> symlinks (`CURRENT.md`, `current.md`, `HANDOFF.md`) plus `.handoff/CURRENT.md` now point here.
> Every fact below was re-verified live this session against HEAD `b5de495c` — not copied from
> older handoffs. This supersedes `.handoff/handoff_2026-12-10T12:20:43Z_INITIAL_TASK.md` and
> all other `CURRENT`/`latest`/`next*` mirror symlinks in the root and `.handoff/` — those are
> stale clutter. Do not chase them; use this file.

## TL;DR — state is GOOD; confirm reproducibility, do not repair or invent work

The research phase (E001–E043) is complete and the committed baseline is healthy.
**The next session's only job is to confirm reproducibility, then stop** — unless the
user explicitly directs new work.

## Verified state (live this session, HEAD `b5de495c`)

- **Branch** `main`, HEAD `b5de495c`.
- **Working tree:** only `src/__pycache__/cache_keys.cpython-312.pyc` differs from HEAD
  (bytecode only; no `experiments/`, `ledger/`, `src/` source, or `scripts/` changes).
- **Environment gap:** `numpy`/`pandas` are **NOT importable** here
  (`ModuleNotFoundError: No module named 'numpy'`). Install deps before any driver,
  `scripts/check.sh`, or verification run. The stdlib-only guard scripts run without deps.
- **No interrupted run:** `.verify_snapshot/` and `.verify_reports/` are absent; no live
  `ACTIVE.json` owner. Nothing to restore.
- **Golden/data baseline:** re-verified PASS live this session (107 artifacts / 35 inputs):
  `check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH",
  `check_data_coverage.py` → "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens,
write another handoff, or commit as a side effect — unless the user explicitly asks.
If any guard fails, stop and report the exact output before changing anything.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"`.
3. **Re-confirm the guards** — run the three PASS commands in Quick Start below.
4. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh` → expect PASS.
5. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py` (quick, ~8 min),
   or `--extended` (~21 min, all 26 committed drivers). Expect **0 differences**
   (E041/E042 tangency-QP drift stays closed per ledger E050). If a run is interrupted,
   recover with `--restore-only`; never commit verification output.
6. **If the run is clean, the research is genuinely done (E001–E043).** Say so and stop;
   do not invent new experiments to look busy.
7. **Propose (do not execute) a handoff-file cleanup.** The tree is ~97% handoff clutter
   (thousands of `handoff_*`/`HANDOFF_*` files plus mirror symlinks in root and `.handoff/`).
   Draft a removal/consolidation plan and surface it for approval. Do **not** run deletions
   unreviewed, do **not** run `scripts/repoint_handoff.py` speculatively, and do **not**
   create new mirror directories or symlinks beyond the canonical pointers.
8. **Only if the user explicitly asks for new research:** open a new pre-registered
   experiment (E044+) per project conventions (gates, falsification expectations,
   sensitivity grid stated before execution). Never re-pin a published number without a
   ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative
  record, not the latest re-run. Never re-pin to silence drift; never commit verification
  output; never leave a verification run half-finished.
- Golden baseline: `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`
  (107 artifacts). Data coverage: `scripts/check_data_coverage.py` vs
  `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050). Do not re-open E049/E050 or the
  E041/E042 ill-conditioned-QP drift — closed; artifacts reproduce with 0 diffs.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  decomposition reported alongside).
- CI workflow cannot be created by automated agents (no `workflows` push permission);
  use local `make check` / `make verify*` equivalents.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                # deps missing here
SEED=42 python3 scripts/check_golden_baseline.py          # PASS (107 artifacts)
SEED=42 python3 scripts/check_goldens_clean.py            # PASS (tree == HEAD)
SEED=42 python3 scripts/check_data_coverage.py            # PASS (35 inputs)
SEED=42 bash scripts/check.sh                             # fast offline sanity check
SEED=42 python3 run_all_verification.py                   # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended        # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --restore-only    # recover goldens if a run is interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned in `ledger/golden_baseline.json`)
- Ledger: `ledger/RESEARCH_LEDGER.md` (surviving validated strategies, E001–E043 dispositions)
- Pinned data: `ledger/data_baseline.json` (35 inputs)
- Orchestration: `run_all_verification.py`, `scripts/check.sh`, `src/batch_run.py`, `src/validate.py`

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for
the next agentic work session in a durable handoff"). This timestamped file in `.handoff/`
is the record; root `.handoff.md`, `CURRENT.md`, `current.md`, `HANDOFF.md`, and
`.handoff/CURRENT.md` were repointed to it as the single durable pointer (no new mirror
directories created). Baseline state is **healthy** at HEAD `b5de495c` — no interrupted
run, no recovery needed, no source/golden/data changes since the last verified state.
No golden/data baseline re-pinned, no verification suite run (deps missing), no
verification output committed, no new research performed, and no commit made by this
session. Changes from this session are limited to this new handoff file, the
canonical-pointer repoint, and the `AGENT_HANDOFF.md` pointer update (the pre-existing
`src/__pycache__/cache_keys.cpython-312.pyc` bytecode diff was already present). The next
session should confirm reproducibility and stop, not write another handoff unprompted.

*This handoff was created for the next agentic work session.*
