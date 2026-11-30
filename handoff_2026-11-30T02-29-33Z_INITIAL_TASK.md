# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T02:29:33Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `72c1108eae6d93d1f837118c4324b82327d1cad2`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — break the handoff-refresh loop

The ledger and prior handoffs document a **runaway handoff-refresh loop**: the
"leave a timestamped handoff" request has repeatedly been answered by writing
*another* handoff instead of doing work. This file is **not** the deliverable.
Do **NOT** manufacture another refresh handoff. Do the real work below, then stop.

## What changed this session (verified, first-hand)

- **Installed the pinned dependencies** — `pip install -r requirements.txt`
  succeeded at the exact pinned versions:
  `numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, pyarrow 26.0.0, statsmodels 0.15.0,
  yfinance 1.7.0` on Python 3.12.3. All import cleanly. This was the concrete
  outstanding blocker (numpy/pandas were previously missing).

## What was actually verified (evidence)

- `SEED=42 bash scripts/check.sh` → **ALL CHECKS PASSED / `=== All checks passed ===`**
  (convention robustness + golden-baseline cleanliness + template validation +
  `py_compile`/import of all 27 experiment drivers).
- `git status --short` → only tracked `__pycache__/*.pyc` bytecode noise modified;
  `experiments/`, `data/`, `ledger/` are clean.
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no live or interrupted
  verification run; nothing to recover).
- `main` == `origin/main` (0 ahead / 0 behind).

## What remains unresolved

- Full reproducibility suites (`verify-quick` ~8 min, `--extended` ~21 min,
  `--full` ~15 min) were **not** run this session — only the fast `check.sh`.
  They are now unblocked because dependencies are installed.
- Research phase is complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. **Do not reopen** closed items: E049/E050
  optimizer determinism and E041/E042 ill-conditioned-QP residual drift.
  **Do not** re-pin E041/E042 to silence drift — there is no remaining
  tolerance violation.

## Approaches already tried and why they are not to be repeated

- Re-creating another generic "project status" handoff (the loop). It adds no
  progress and is explicitly rejected by the controller prompt
  (".github/scripts/kilo-controller.sh", rule 8) and by prior handoffs.
- Re-running the full verification suite without first installing deps — it
  would have failed on `ModuleNotFoundError: numpy`. Deps are now installed.

## Initial task for next session (ONE precise task, prioritized)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, or modify canonical artifacts unprompted.**

Concrete next step (do this, then stop — do not refresh the handoff):

1. Run the fast full verification now that deps exist:
   `SEED=42 python3 run_all_verification.py`  (~8 min, `verify-quick`).
   - It backs up `experiments/*.json` and restores them afterward.
   - **Do not leave it half-finished.** If interrupted, recover with
     `SEED=42 python3 run_all_verification.py --restore-only`.
   - Confirm it ends green and that `scripts/check_goldens_clean.py` /
     `scripts/check_golden_baseline.py` still pass (baseline unchanged).
2. If green, report the result and stop. If it fails, capture the exact failing
   driver + diff as evidence in the next handoff — do not re-pin goldens.

## Key files

- `ledger/RESEARCH_LEDGER.md` — surviving strategies, decisions, gates
- `ledger/golden_baseline.json` — SHA-256 of canonical artifacts
- `ledger/data_baseline.json` — SHA-256 of pinned data caches
- `src/portfolio_opt.py` — optimizer with exact KKT active-set (E050 fix)
- `tests/test_portfolio_opt.py` — validates solver on constraints, not exit status
- `scripts/check.sh` — fast integrity gate (convention + goldens + imports)

## Reproducibility notes

- **Seed:** always `SEED=42` (walk-forward + placebo RNG).
- **Convention:** close-to-close primary (v1.2.3); overnight decomposition reported alongside.
- **Offline:** verification runs with `QUANT_RESEARCH_OFFLINE=1`; missing cache = hard fail.

*This handoff is durable across sessions. Do not replace it with another refresh;
do the real work above, then stop.*