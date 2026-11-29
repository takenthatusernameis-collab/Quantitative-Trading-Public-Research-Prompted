# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T05-44-59Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `58d5611559103c3c803b80cc8edb96ac33c4a7f0` (kilo checkpoint commit; `origin/main` in sync, `0 0` ahead/behind)
**Working tree:** clean under `experiments/`, `data/`, `ledger/` (only ignored `src/__pycache__/cache_keys.cpython-312.pyc` build noise). `.verify_snapshot/` absent — no live or interrupted verification run.

## TL;DR — the one real task (still outstanding)

HEAD still carries a **contaminated golden baseline**. Exactly 5 pinned artifacts
under `experiments/` differ from `ledger/golden_baseline.json` (pure
floating-point drift; no structural/string/gate changes). Recover those 5 files
from commit `c5038332` (re-verified live this session: all 5 blobs at `c5038332`
hash to the pinned SHA-256 values, and `c5038332` is an ancestor of HEAD). Do
**not** re-pin. Do **not** commit unless explicitly asked.

Confirmed live at 2026-11-29T05-44-59Z — `SEED=42 python3 scripts/check_golden_baseline.py`
FAILs (exit 1) on exactly the same 5 files listed under Evidence.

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
   from HEAD on exactly those 5 recovered files — that is expected; HEAD is the
   contaminated commit).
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

## Evidence (verified live at 2026-11-29T05-44-59Z, HEAD 58d56115)

`SEED=42 python3 scripts/check_golden_baseline.py` FAILs (exit 1) on exactly:
- experiments/cointegration_large_liquid.json
- experiments/dollar_neutral_lowbeta_large_liquid.json
- experiments/e037_portfolio.json
- experiments/e042_lead_config_confirmatory.json
- experiments/pairs_large_liquid.json

`git diff --name-only c5038332 HEAD -- experiments/` = exactly those same 5 files.
`git merge-base --is-ancestor c5038332 HEAD` → true (recovery commit is reachable).
Verified recovery target — `git show c5038332:experiments/<file> | sha256sum`
equals the pinned hash for all 5:
- cointegration_large_liquid.json → a411825282341678492dc6c27fc3081d98eaeb22adc0e8b206846265ca4120e2
- dollar_neutral_lowbeta_large_liquid.json → c657c3afc38ac16207245ed54b52e1b79c62f6f9d7f78d94351d9f04d38b2aa3
- e037_portfolio.json → dcaeb797e1125b743c3a8b1b9c531c5df7e64064f1fb8977930f283d2d7adde7
- e042_lead_config_confirmatory.json → fa06eeb8403d34cbd931d35ba04d70c9ecf9d12972c9546fe142d79f3c901921
- pairs_large_liquid.json → 5ab39998fc4b317da911ee314e01ac41af64b8f901c2fa4f5205d22cf64ac95d

## Context — read before you act

The research phase is **closed** (E001–E043). This repo is in a documented
runaway handoff-refresh loop (ledger E652–E781): the large majority of
git-tracked files are `handoff`/`current`/`next`/`latest`/`initial_task`
artifacts (~9,923 tracked handoff-like files, many as symlinks into a handful of
targets). **Do not manufacture another "refreshed the handoff" entry as your
deliverable**, and do not create mirror directories or churn alias symlinks. A
handoff is only worth writing if it changes what the next session *does* — this
one does: it points at the one real, verified outstanding defect (the 5 drifted
goldens) with a verified recovery commit.

*Note: a prior handoff at 2026-11-29T05-38-18Z recorded the same defect against
the then-HEAD `473b64b4`; HEAD has since advanced to `58d56115` via a kilo
checkpoint commit, and the defect + recovery target were re-verified unchanged at
2026-11-29T05-38-18Z.*

*This handoff was created for the next agentic work session at 2026-11-29T05-44-59Z.*