# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-30T04:23:57Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `f9c49533` (last visible commit; `chore(kilo): checkpoint agent session`)
**Working tree:** clean for `experiments/`, `data/`, `ledger/` (only ignored `scripts/__pycache__/` / `src/__pycache__/` / `tests/__pycache__/` bytecode shows as modified). `.verify_snapshot/` and `.verify_reports/` absent (no live/interrupted verification run).

> Carried forward from the prior handoff `HANDOFF_2026-11-30T03-29-53Z_INITIAL_TASK.md` (HEAD `4073c85c`). HEAD has since advanced to `f9c49533` via `chore(kilo): checkpoint agent session` commits; the prior handoff's real-task state (5 drifted goldens, recovery source `c5038332`) has NOT been re-verified at this HEAD and is NOT confirmed done. Re-verify before acting.

## TL;DR — the one real task (pending re-verification)

**HEAD may carry a contaminated golden baseline.** Per the prior handoff, 5 of the 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json`, purely by floating-point drift (JSON shape/top-level keys identical — no structural/string/gate-flag changes). This is a verification-run capture, exactly the checkpoint-capture failure mode AGENTS.md warns about. **Recover the 5 files from commit `c5038332`; do NOT re-pin.**

The 5 drifted files (from prior handoff; re-hash at this HEAD before acting):
- `experiments/cointegration_large_liquid.json`  (pinned `a411825…4120e2`)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`  (pinned `c657c3a…38b2aa3`)
- `experiments/e037_portfolio.json`  (pinned `dcaeb79…d2d7adde7`)
- `experiments/e042_lead_config_confirmatory.json`  (pinned `fa06eeb…f3c901921`)
- `experiments/pairs_large_liquid.json`  (pinned `5ab3999…f64ac95d`)

Recovery source: `c5038332` (last known clean baseline; ancestor of HEAD; blobs were re-confirmed equal to pinned values in the prior session).

## Initial Task (run in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not, as of this handoff). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Re-verify the baseline state at this HEAD** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files above (confirm before recovering).
3. **Provision deps** — `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional).
4. **Recover the canonical baseline (surgical, 5 files):**
   ```bash
   git checkout c5038332 -- \
     experiments/cointegration_large_liquid.json \
     experiments/dollar_neutral_lowbeta_large_liquid.json \
     experiments/e037_portfolio.json \
     experiments/e042_lead_config_confirmatory.json \
     experiments/pairs_large_liquid.json
   ```
   (Broad equivalent, safe because only these 5 differ: `git checkout c5038332 -- experiments/`.)
5. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. **Surface the diff to the user and commit ONLY if asked.** After step 4 the working tree holds the clean baseline while HEAD still holds the capture, so `check_goldens_clean.py` will report a working-tree-vs-HEAD difference *until the recovery is committed*. That is expected. Commit the 5 restored files (message noting it reverts a verification-run capture, per AGENTS.md) only on explicit user approval; then `check_goldens_clean.py` returns to PASS.
7. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (35 inputs).
8. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps from step 3).

## Real-work task list (do these instead of refreshing the handoff)

1. **Fix the baseline (above) and commit the recovery** — restoring the 5 files from `c5038332` reverts a verification-run capture. Surface the diff; commit only if the user asks.
2. **Run real verification** — after deps are installed, `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences) **without re-pinning**.
3. **If the extended run is clean, the research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments to look busy.
4. **Propose (do not execute) a handoff-file cleanup.** Thousands of root handoff files dominate the tree and are actively harmful. Draft a removal plan and surface it for approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
5. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md — do not violate)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. **Never re-pin to silence drift; never commit verification output; never leave a run half-finished.**
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                   # deps (numpy missing in this env per prior note)
SEED=42 python3 scripts/check_golden_baseline.py             # confirm FAIL (5) before recovery
SEED=42 python3 scripts/check_goldens_clean.py               # working tree == HEAD
git checkout c5038332 -- experiments/                        # recover canonical baseline (5 files)
SEED=42 python3 scripts/check_golden_baseline.py             # expect ALL 107 MATCH after recovery
SEED=42 python3 scripts/check_data_coverage.py               # PASS (35 inputs)
SEED=42 bash scripts/check.sh                                # fast offline sanity check
SEED=42 python3 run_all_verification.py --restore-only       # recover goldens if a run is interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Recovery commit: `c5038332` (last known clean baseline; ancestor of HEAD, blobs match pinned)

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). This file is the timestamped record. Baseline state is carried forward from the prior handoff and marked pending re-verification at HEAD `f9c49533`; no golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made (recovery left uncommitted pending explicit direction). It leads with the broken baseline so the next session fixes real state instead of writing another handoff.

*This handoff was created for the next agentic work session at 2026-11-30T04:23:57Z.*
