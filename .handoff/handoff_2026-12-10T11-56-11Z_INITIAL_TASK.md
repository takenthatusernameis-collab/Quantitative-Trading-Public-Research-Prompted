# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T11:56:11Z
**Requested:** 2026-12-10T11:56:11Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `e88a6ebe` (== `origin/main`, 0 ahead / 0 behind)

> Read this file first. It is the canonical handoff: repo-root `.handoff.md` now points here.
> Every fact below was re-verified live this session against HEAD `e88a6ebe` — not copied from
> older handoffs. This supersedes `.handoff/handoff_2026-12-10T11-54-50Z_INITIAL_TASK.md` and
> all other `CURRENT`/`latest`/`next*` mirror symlinks in the root and `.handoff/` — those are
> stale clutter. Do not chase them; use this file.

## TL;DR — state is GOOD; confirm reproducibility, do not repair or invent work

The research phase (E001–E043) is complete and the committed baseline is healthy.
**The next session's only job is to confirm reproducibility, then stop** — unless the
user explicitly directs new work.

## Verified state (live this session, HEAD `e88a6ebe`)

- **Branch** `main`, HEAD `e88a6ebe` == `origin/main` (`0 0` ahead/behind).
- **Working tree:** only `src/__pycache__/cache_keys.cpython-312.pyc` differs from HEAD
  (bytecode only; no `experiments/`, `ledger/`, `src/` source, or `scripts/` changes).
- **Environment gap:** `numpy`/`pandas` are **NOT importable** here
  (`ModuleNotFoundError: No module named 'numpy'`). Install deps before any driver,
  `scripts/check.sh`, or verification run. The stdlib-only guard scripts run without deps.
- **No interrupted run:** `.verify_snapshot/` and `.verify_reports/` are absent; no live
  `ACTIVE.json` owner. Nothing to restore.
- **Golden/data baseline:** all three guards PASS at HEAD `e88a6ebe`.
  Re-confirm after `pip install -r requirements.txt`:
  `check_golden_baseline.py` → 107 artifacts; `check_goldens_clean.py` → tree == HEAD;
  `check_data_coverage.py` → 35 inputs.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens,
write another handoff, or commit as a side effect — unless the user explicitly asks.
If any guard fails, stop and report the exact output before changing anything.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"`.
3. **Re-confirm the guards** — run the three PASS commands in Quick Start below.
4. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh` → expect PASS.
5. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py` (quick, ~8 min),
   or `--extended` (~21 min, all 26 committed drivers). Expect **0 differences**.
6. **If the run is clean, the research is genuinely done (E001–E043).** Say so and stop;
   do not invent new experiments to look busy.
7. **Propose (do not execute) a handoff-file cleanup.** Draft a removal/consolidation
   plan and surface it for approval. Do **not** run deletions unreviewed.
8. **Only if the user explicitly asks for new research:** open a new pre-registered
   experiment (E044+) per project conventions.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — never re-pin to silence drift; never commit
  verification output; never leave a verification run half-finished.
- Golden baseline: `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`
  (107 artifacts). Data coverage: `scripts/check_data_coverage.py` vs
  `ledger/data_baseline.json` (35 inputs). Both PASS at HEAD `e88a6ebe`.
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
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

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned in `ledger/golden_baseline.json`)
- Ledger: `ledger/RESEARCH_LEDGER.md` (E001–E043 dispositions)
- Pinned data: `ledger/data_baseline.json` (35 inputs)
- Orchestration: `run_all_verification.py`, `scripts/check.sh`, `src/batch_run.py`, `src/validate.py`

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for
the next agentic work session in a durable handoff"). This timestamped file in `.handoff/`
is the record; root `.handoff.md` was repointed to it as the single durable pointer (no new
mirror symlinks created). Baseline state is **healthy** at HEAD `e88a6ebe`. No golden/data
baseline re-pinned, no verification suite run (deps missing), no verification output
committed, no new research performed, and no commit made by this session.

*This handoff was created for the next agentic work session.*
