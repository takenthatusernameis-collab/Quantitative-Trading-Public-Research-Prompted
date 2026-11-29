# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-29T11:05:27Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — `13da505214886f9e8b155428ad918d6eb0fceaae` (== origin/main, `0 0` ahead/behind)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean (`git status --short` empty). No `.verify_snapshot/` (no live/interrupted verification run).

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**: **5 of 107** pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. The working tree matches HEAD
(`check_goldens_clean.py` → PASS), but the *pinned* baseline does not match HEAD
(`check_golden_baseline.py` → FAIL on 5 files). This is the same incident class recorded
in AGENTS.md (checkpoint commits capturing verification output). **Recover the 5 files
from commit `c5038332`; do NOT re-pin.**

The 5 drifted files (pinned sha256 == `c5038332` blob content, verified this session):
- `experiments/cointegration_large_liquid.json`  (pinned `a411825…`)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`  (pinned `c657c3a…`)
- `experiments/e037_portfolio.json`  (pinned `dcaeb79…`)
- `experiments/e042_lead_config_confirmatory.json`  (pinned `fa06eeb…`)
- `experiments/pairs_large_liquid.json`  (pinned `5ab3999…`)

Verified facts (this session, 2026-11-29T11:05:27Z):
- `git merge-base --is-ancestor c5038332 HEAD` → YES (safe to `git checkout c5038332 -- …`).
- `git show c5038332:experiments/<file> | sha256sum` equals the pinned hash for all 5.
- `scripts/check_data_coverage.py` → PASS (all 35 pinned data inputs present/tracked/unchanged).
- `scripts/check_goldens_clean.py` → PASS (working tree == HEAD).

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff).
2. Provision deps if needed: `python3 -m pip install -r requirements.txt`.
3. Reproduce the failure: `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files above.
4. Recover the pinned blobs: `git checkout c5038332 -- experiments/` (only those 5 files differ; `c5038332` is an ancestor of HEAD and its blobs match the pinned sha256 exactly — verified).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
6. Show the diff for the 5 files and **commit the recovery only if the user explicitly asks.**
7. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS.
8. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).

## Key Constraints (do not violate)

- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code change that alters a published number, and that change must be recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- **Never commit verification output.** If a run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout c5038332 -- experiments/`. Plain `git checkout -- experiments/` restores whatever HEAD holds — the contaminated state here — so use `c5038332`.
- **Never leave a verification run half-finished.**
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- **Commit only on explicit user request.**
- Do not re-open closed items (E049/E050 optimizer determinism + exact KKT active-set enumeration; E041/E042 ill-conditioned-QP drift — all closed, artifacts reproduce with 0 diffs at the 2026-11-23T05:17Z measurement).

## Context

Research phase complete (E001–E043); surviving validated strategies are in
`ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107 files,
SHA-256 pinned in `ledger/golden_baseline.json`). This contamination is the class of
incident recorded in AGENTS.md (commits `d6042b0`/`9f20def`, `1623923`, `701ed78`), where
a checkpoint commit captured verification output and silently replaced the baseline.

Note: the previous handoff `HANDOFF_2026-11-29T11-03-18Z_INITIAL_TASK.md` reported the
tree as "clean" because it only checked HEAD-match (`check_goldens_clean.py`) and not the
pinned baseline (`check_golden_baseline.py`). This handoff corrects that: the pinned
baseline IS contaminated and is the real task.

## Handoff provenance

Supersedes `HANDOFF_2026-11-29T11-03-18Z_INITIAL_TASK.md`. This file is the authoritative
initial-task message for the next session. `.handoff.md` is repointed to this file.

Handoff written by agent at 2026-11-29T11:05:27Z.