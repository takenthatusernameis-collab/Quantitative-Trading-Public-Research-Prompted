# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-07T11:48:12Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `1a7d89b4` (== `origin/main`, `0 0` ahead/behind); working tree clean

## TL;DR — state believed GOOD; next session confirms reproducibility, no repair or invention needed

The research phase (E001–E043) is complete per `ledger/RESEARCH_LEDGER.md`.
**The next session's job is to confirm reproducibility, not to repair state or invent work.**

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens,
or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"`. (`numpy`/`pandas` were not importable in the prior
   session; the guard scripts are stdlib-only and run without deps.)
3. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh` → expect PASS
   (convention robustness + template validation + the three stdlib guards below).
4. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py` (quick, ~8 min),
   or `--extended` (~21 min) to re-run all 26 committed drivers. Expect **0 differences**.
   If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`.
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
  `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py` vs
  `ledger/data_baseline.json`.
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported
  alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration;
  E041/E042 ill-conditioned QP drift.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt   # provision env
SEED=42 python3 scripts/check_golden_baseline.py   # 107 artifacts vs ledger
SEED=42 python3 scripts/check_goldens_clean.py     # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py     # 35 pinned data inputs
SEED=42 bash scripts/check.sh                      # fast offline sanity check
SEED=42 python3 run_all_verification.py            # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --restore-only   # recover goldens if interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for the
next agentic work session in a durable handoff"). Baseline state believed healthy from the
prior handoff; no verification suite run this session, no verification output committed, no
new research performed, no commit made. It leads with the verified-good state so the next
session confirms reproducibility instead of repairing state or writing another handoff.

*This handoff was created for the next agentic work session.*
