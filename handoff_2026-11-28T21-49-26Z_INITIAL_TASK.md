# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T21:49:26Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `1a41d57a343a609317820ce983cb727008c8101f` (== `origin/main`, `0 0`)

## TL;DR — no specific task is queued

This handoff carries **no assigned research task** for the next session. The repository is in a clean, idle state.
The next agentic work session should **await explicit user direction** before executing any experiment, re-pin,
recovery, or commit. Do not invent work to look busy; do not refresh this handoff as a substitute for real work.

## Verified state (2026-11-28T21:49:26Z)

- **HEAD** `1a41d57a343a609317820ce983cb727008c8101f` == `origin/main`; branch `main`; `0 0` ahead/behind.
- Working tree clean of tracked source changes (only ignored `src/__pycache__/` artifacts differ).
- No interrupted verification run: `.verify_snapshot/` and `.verify_reports/` are absent; no live run owns the snapshot.
- **Environment gap not confirmed this session:** `numpy`/`pandas` were not importable in the prior session
  (`ModuleNotFoundError: No module named 'numpy'`). Confirm `python3 -c "import numpy, pandas"` before running
  any driver or the verification suite; run `python3 -m pip install -r requirements.txt` if missing.
- The guard scripts (`check_golden_baseline.py`, `check_data_coverage.py`, `check_goldens_clean.py`) are stdlib-only
  and run without dependencies.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, write verification output,
or commit unless the user explicitly asks.

1. **Await user direction** — this session has no assigned task. Ask the user what to work on before running
   any experiment, recovery, or commit.
2. **(Optional, only if the user asks to verify state)** Provision environment: `python3 -m pip install -r
   requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. **(Optional, only if the user asks)** Re-check canonical baselines:
   - `SEED=42 python3 scripts/check_golden_baseline.py` (107 artifacts vs `ledger/golden_baseline.json`)
   - `SEED=42 python3 scripts/check_data_coverage.py` (35 inputs vs `ledger/data_baseline.json`)
   - `SEED=42 bash scripts/check.sh` (fast offline convention check, seconds)
4. **If a verification run was interrupted** (rare), recover goldens with `SEED=42 python3
   run_all_verification.py --restore-only`; never leave a run half-finished.
5. **Surface any findings to the user and commit only if explicitly asked.**

## Real-work task list (none queued)

None. The surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md` (research phase E001–E043
complete). Do not open new experiments (E044+) unless the user explicitly requests one, pre-registered per project
conventions.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest
  re-run. Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` (107 artifacts); data coverage by
  `scripts/check_data_coverage.py` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`,
  ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned
  QP drift.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                # deps, if missing
python3 -c "import numpy, pandas"                         # confirm imports
SEED=42 python3 scripts/check_golden_baseline.py          # 107 pinned artifacts
SEED=42 python3 scripts/check_data_coverage.py            # 35 pinned data inputs
SEED=42 bash scripts/check.sh                             # fast offline sanity check
SEED=42 python3 run_all_verification.py --restore-only    # only if a run was interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for the next agentic
work session in a durable handoff"). `.handoff.md` is the durable pointer and is re-pointed here each session;
a matching timestamped `handoff_<ts>Z_INITIAL_TASK.md` is also written at root. No golden/data baseline re-pinned,
no verification suite run, no verification output committed, no new research performed, no commit made.

*This handoff was created for the next agentic work session.*
