# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T01-55-04Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `6cc4a82d chore(kilo): checkpoint agent session`
**Working tree:** clean except ignored `src/__pycache__/cache_keys.cpython-312.pyc` (build artifact). `.verify_snapshot/` absent (no live verification run). Deps installed and importable (numpy, pandas, scipy, pyarrow, statsmodels).

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**. Exactly 5 of the 107 pinned
artifacts under `experiments/` differ from `ledger/golden_baseline.json`
(pure floating-point drift; no structural/string/gate changes). Recover those
5 files from commit `c5038332`. Do **not** re-pin. Do **not** commit unless
explicitly asked.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision environment — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`.
3. Reproduce the failure — `SEED=42 python3 scripts/check_golden_baseline.py`
   (expect FAIL on the 5 files listed under Evidence).
4. Recover the canonical baseline (surgical, 5 files only):
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
5. Verify recovery — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS)
   and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree now differs
   from HEAD on exactly those 5 recovered files).
6. Run `SEED=42 bash scripts/check.sh`; expect all pass. Then stop.

## Constraints / gates (never move post-hoc)

- Do **not** re-pin `experiments/` artifacts to silence drift. Re-pinning only
  happens via `check_golden_baseline.py --update` after a *deliberate* code
  change recorded in `ledger/RESEARCH_LEDGER.md` (E050 precedent).
- Do **not** commit verification output or recovered goldens unless explicitly asked.
- `experiments/*.json` are canonical research artifacts; `run_all_verification.py`
  backs them up and restores them — never leave a verification run half-finished.
- If interrupted mid-recovery: `SEED=42 python3 run_all_verification.py --restore-only`
  (or `git checkout c5038332 -- experiments/<file>` for the 5 files).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.

## Evidence (FAIL list at 2026-11-29T01-55-04Z)

`SEED=42 python3 scripts/check_golden_baseline.py` FAILs (exit 1) on exactly:
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

**Recovery commit verified (2026-11-29T01-55-04Z):** the 5 files at `c5038332`
hash to the exact SHA-256 values pinned in `ledger/golden_baseline.json`
(a411825… / c657c3a… / dcaeb79… / fa06eeb… / 5ab3999…), so the `git checkout`
in step 4 is guaranteed to restore the canonical baseline.

## Context — read before you act

The research phase is **closed** (E001–E043). This repo is in a documented
runaway handoff-refresh loop (ledger E652–E777): ~94.5% of git-tracked files
are `handoff`/`current`/`next`/`latest`/`initial_task` artifacts. **Do not
manufacture an E779-style "refreshed the handoff" entry as your deliverable**,
and do not create mirror directories or repoint alias symlinks. A handoff is
only worth writing if it changes what the next session *does* — this one does:
it points at the one real, verified outstanding defect (the 5 drifted goldens)
and certifies the recovery commit by hash.

*This handoff was created for the next agentic work session at 2026-11-29T01-55-04Z.*