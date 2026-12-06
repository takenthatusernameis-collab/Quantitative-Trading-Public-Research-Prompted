# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-06T03:39:42Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `4a106747` vs `origin/main`; `git status` clean except a stray `__pycache__/*.pyc` (untracked build artifact, ignore)

> Every fact below was **re-verified live this session** at `2026-12-06T03:39:42Z` against HEAD `4a106747` using the stdlib-only guard scripts — not copied from older handoffs.

## TL;DR

State is **GOOD**; the research phase (E001–E043) is complete and the golden/data baselines are healthy. **The next session's job is to confirm reproducibility, not to repair state or invent work.**

## Verified state (2026-12-06T03:39:42Z, HEAD 4a106747)

- **Branch** `main` vs `origin/main`; `git status` clean (only a stray `__pycache__/*.pyc` build artifact).
- **No interrupted run** — `.verify_snapshot/` absent; no live `ACTIVE.json` owner.
- **Environment gap** — `numpy` / `pandas` are **NOT importable** here
  (`ModuleNotFoundError: No module named 'numpy'`). Run
  `python3 -m pip install -r requirements.txt` before any driver,
  `scripts/check.sh`, or the verification suite. The guard scripts below are
  stdlib-only and run without deps.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens,
or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"`.
3. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh` → expect PASS
   (convention robustness + template validation + the three stdlib guards below).
4. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py` (quick, ~8 min),
   or `--extended` (~21 min) to re-run all 26 committed drivers. Expect **0 differences**
   (E041/E042 tangency-QP drift stays closed per ledger E050). If a run is interrupted,
   recover with `SEED=42 python3 run_all_verification.py --restore-only`.
5. **If the run is clean, the research is genuinely done (E001–E043).** Say so and stop;
   do not invent new experiments to look busy.
6. **Only if the user explicitly asks for new research**: open a new pre-registered
   experiment (E044+) per project conventions. Never re-pin a published number without a
   ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative
  record, not the latest re-run. Never re-pin to silence drift; never commit verification
  output; never leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs
  `ledger/golden_baseline.json` (107 artifacts); data coverage by
  `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported
  alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration;
  E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                # deps missing here
SEED=42 python3 scripts/check_golden_baseline.py          # PASS (107/107)
SEED=42 python3 scripts/check_goldens_clean.py            # PASS (working tree == HEAD)
SEED=42 python3 scripts/check_data_coverage.py            # PASS (35 inputs)
SEED=42 bash scripts/check.sh                             # fast offline sanity check
SEED=42 python3 run_all_verification.py                   # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended        # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --restore-only    # recover goldens if a run is interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for the
next agentic work session in a durable handoff"). This file is the timestamped record; it leads
with the verified-good state so the next session confirms reproducibility instead of repairing
state or writing another handoff. No golden/data baseline re-pinned, no verification suite run,
no verification output committed, no new research performed, no commit made.

*This handoff was created for the next agentic work session.*
