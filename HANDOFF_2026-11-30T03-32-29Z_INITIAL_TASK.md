# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-30T03:32:29Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `f53ac662` (`chore(kilo): checkpoint agent session`)
**Working tree:** clean for `experiments/`, `data/`, `ledger/`. No `.verify_snapshot/` and no `.verify_reports/` (no live or interrupted verification run).

> **Correction to the prior handoff.** The previous handoff `HANDOFF_2026-11-30T03-29-53Z_INITIAL_TASK.md` (HEAD `4073c85c`) reported a *contaminated golden baseline* — 5 drifted artifacts under `experiments/` to be recovered from commit `c5038332`. **That is no longer true at this HEAD.** HEAD has advanced to `f53ac662` and the baseline is now fully clean (verified below). Do **not** run the `git checkout c5038332 -- experiments/` recovery from the prior handoff — it is obsolete and would *re-introduce* drift. The real state is captured in this file.

## TL;DR — baseline is CLEAN; research phase is complete

All three integrity checks pass at HEAD `f53ac662` (re-verified this session, read-only):

- `scripts/check_golden_baseline.py` → **ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT** (exit 0). The 5 previously-drifted files now match `ledger/golden_baseline.json`.
- `scripts/check_goldens_clean.py` → **ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD** (exit 0).
- `scripts/check_data_coverage.py` → **ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED** (exit 0).

Deps present: numpy 2.5.4, pandas, scipy, pyarrow, statsmodels, yfinance. `cvxpy` absent (optional; optimizer falls back to `scipy.optimize`).

Per AGENTS.md the research phase is complete (E001–E043; surviving strategies in `ledger/RESEARCH_LEDGER.md`). There is **no open research task** and **no broken state to fix**. The next session's job is to *confirm reproducibility with a real verification run*, not to repair anything or to write another handoff.

## Initial Task (run in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, commit verification output, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not, as of this handoff). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Re-confirm the clean baseline at this HEAD** (read-only, seconds):
   ```bash
   SEED=42 python3 scripts/check_golden_baseline.py   # expect ALL 107 MATCH
   SEED=42 python3 scripts/check_goldens_clean.py     # expect MATCH HEAD
   SEED=42 python3 scripts/check_data_coverage.py     # expect 35/35
   ```
   If any of these now FAIL, stop and surface the diff — do not re-pin.
3. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm every extended driver reproduces with 0 differences (E041/E042 tangency-QP drift stays closed) **without re-pinning**. The run backs up and restores `experiments/*.json` itself; if it is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`.
4. **If the extended run is clean, the research is genuinely done.** Say so and stop; do **not** invent new experiments to look busy.
5. **Propose (do not execute) a handoff-file cleanup.** Thousands of root `HANDOFF_*` / `handoff_*` files dominate the tree and are actively harmful. Draft a removal plan and surface it for approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
6. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md — do not violate)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. **Never re-pin to silence drift; never commit verification output; never leave a run half-finished.**
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050). The E050 exact active-set KKT enumeration makes E041/E042 bit-reproducible.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
SEED=42 python3 scripts/check_golden_baseline.py             # ALL 107 MATCH (clean)
SEED=42 python3 scripts/check_goldens_clean.py               # MATCH HEAD (clean)
SEED=42 python3 scripts/check_data_coverage.py               # 35/35 (clean)
SEED=42 bash scripts/check.sh                                # fast offline sanity check (deps present)
SEED=42 python3 run_all_verification.py --extended           # real reproducibility run (~21 min)
SEED=42 python3 run_all_verification.py --restore-only       # recover goldens if a run is interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Recovery commit (historical, **not** needed now): `c5038332` — do not use; baseline is already clean at `f53ac662`.

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). This file is the timestamped record. It **corrects** the prior handoff's stale broken-baseline claim: at HEAD `f53ac662` the golden baseline, goldens-vs-HEAD, and data coverage all pass (re-verified read-only this session). No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made. It leads with the now-clean state and the single real next step (a real `--extended` reproducibility run) so the next session confirms the work instead of repairing a problem that no longer exists or writing another handoff.

*This handoff was created for the next agentic work session at 2026-11-30T03:32:29Z.*