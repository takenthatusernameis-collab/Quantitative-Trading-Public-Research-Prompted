# INITIAL TASK — Handoff for Next Agentic Work Session

**Timestamp (UTC): 2026-11-29T08:43:17Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `3666e5565396a7eb47a3ace46c47bf1450ac3cbe` (== `origin/main`)
**Working tree:** clean (`git status --short` empty). No `.verify_snapshot/`.
**Supersedes:** the incorrect `HANDOFF_2026-11-29T07-43-09Z_INITIAL_TASK.md`
(which claimed "clean / await instructions" without running the baseline check).
This handoff reflects the **live-verified** state at the timestamp above.

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**. Exactly **5** pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point drift;
no structural/string/gate changes). The drift is **committed into HEAD**, not a
working-tree artifact (`check_goldens_clean.py` passes → goldens match HEAD).
Recover those 5 files surgically from commit `c5038332` (an ancestor of HEAD whose
blobs hash to the pinned SHA-256 values). Do **not** re-pin. Do **not** commit
unless explicitly asked.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. (If needed) provision env — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`.
3. Reproduce the failure — `SEED=42 python3 scripts/check_golden_baseline.py`
   (expect FAIL on the 5 files under Evidence).
4. Recover the canonical baseline (surgical, 5 files only):
   ```
   git checkout c5038332 -- \
     experiments/cointegration_large_liquid.json \
     experiments/dollar_neutral_lowbeta_large_liquid.json \
     experiments/e037_portfolio.json \
     experiments/e042_lead_config_confirmatory.json \
     experiments/pairs_large_liquid.json
   ```
5. Verify recovery — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS).
   `SEED=42 python3 scripts/check_goldens_clean.py` will now report the working tree
   differs from HEAD on exactly those 5 recovered files — **expected** (HEAD is the
   contaminated commit; do not "fix" this by committing).
6. Run `SEED=42 bash scripts/check.sh`; expect all green. Then **stop**.

## Evidence (verified live at 2026-11-29T08:43:17Z, HEAD 3666e556)

`SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL (exit 1)** on exactly:
- `experiments/cointegration_large_liquid.json`
  (pinned `a411825…`, actual `33a35b18…`)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
  (pinned `c657c3af…`, actual `d946bdd6…`)
- `experiments/e037_portfolio.json`
  (pinned `dcaeb797…`, actual `4eedc526…`)
- `experiments/e042_lead_config_confirmatory.json`
  (pinned `fa06eeb8…`, actual `71c04548…`)
- `experiments/pairs_large_liquid.json`
  (pinned `5ab39998…`, actual `07f258de…`)

`SEED=42 python3 scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS
MATCH HEAD` (exit 0) — contamination is committed into HEAD, so recovery must come
from `c5038332`, **not** `git checkout -- experiments/`.

`git diff --name-only c5038332 HEAD -- experiments/` = exactly those same 5 files.
`git merge-base --is-ancestor c5038332 HEAD` succeeds. Recovery target blobs at
`c5038332` hash to the pinned values (verified via `git cat-file -p | sha256sum`):
- cointegration_large_liquid.json → `a411825282341678492dc6c27fc3081d98eaeb22adc0e8b206846265ca4120e2`
- dollar_neutral_lowbeta_large_liquid.json → `c657c3afc38ac16207245ed54b52e1b79c62f6f9d7f78d94351d9f04d38b2aa3`
- e037_portfolio.json → `dcaeb797e1125b743c3a8b1b9c531c5df7e64064f1fb8977930f283d2d7adde7`
- e042_lead_config_confirmatory.json → `fa06eeb8403d34cbd931d35ba04d70c9ecf9d12972c9546fe142d79f3c901921`
- pairs_large_liquid.json → `5ab39998fc4b317da911ee314e01ac41af64b8f901c2fa4f5205d22cf64ac95d`

## Context — read before you act

The research phase is **closed** (E001–E043). This repo is in a documented runaway
handoff-refresh loop (ledger E652–E780): most git-tracked files are
`handoff`/`current`/`next`/`latest`/`initial_task` artifacts, and concurrent sessions
write near-duplicate handoffs each minute. **Do not add to that churn.** Do not
manufacture another "refreshed the handoff" entry as a deliverable, and do not create
mirror dirs or alias symlinks. A handoff is only worth writing if it changes what the
next session *does* — this one does (it corrects the false "clean" claim and hands you
the real recovery). The single verified outstanding defect is the 5 drifted goldens
above, with a verified recovery commit (`c5038332`).

## Constraints / gates (never move post-hoc)

- Do **not** re-pin `experiments/` artifacts to silence drift. Re-pinning only happens
  via `check_golden_baseline.py --update` after a *deliberate* code change recorded in
  `ledger/RESEARCH_LEDGER.md` (E050 precedent).
- Do **not** commit verification output or recovered goldens unless explicitly asked.
- `experiments/*.json` are canonical research artifacts; `run_all_verification.py`
  backs them up and restores them — never leave a verification run half-finished.
- If interrupted mid-recovery: `SEED=42 python3 run_all_verification.py --restore-only`
  (or `git checkout c5038332 -- experiments/<file>` for the 5 files).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Optimizer: validate on problem constraints, not solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050 — closed, artifacts reproduce 0 diffs).
- CI workflow cannot be created by automated agents. Use local `make check/verify/*`.

## First steps (verify state)

- `git log -1 --format="%H"` and `git status --short experiments/ data/ ledger/` —
  confirm HEAD == origin/main and canonical artifacts unmodified.
- Confirm no `.verify_snapshot/` directory exists (no interrupted run to recover).
- Read `ledger/RESEARCH_LEDGER.md` for surviving validated strategies and open items.

*This handoff was created for the next agentic work session at 2026-11-29T08:43:17Z.*