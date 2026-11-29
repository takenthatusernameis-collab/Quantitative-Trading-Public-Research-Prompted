# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T11:07:21Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `358a7dfa` (== `origin/main`, `0 0` ahead/behind)
**Snapshot state:** no `.verify_snapshot/` and no `.verify_reports/` (no live/interrupted verification run)

## TL;DR — the one real task (verified this session)

HEAD carries a **contaminated golden baseline**: exactly **5 of the 107** pinned
artifacts under `experiments/` differ from `ledger/golden_baseline.json`.
`scripts/check_goldens_clean.py` PASSES (working tree == HEAD) while
`scripts/check_golden_baseline.py` FAILS — the signature of a
`chore(kilo): checkpoint agent session` commit that captured verification output
and replaced the canonical baseline (AGENTS.md failure mode; precedents
`d6042b0`/`9f20def`, `1623923`, `701ed78`). **Recover the 5 files from commit
`c5038332`; do NOT re-pin.**

The 5 drifted files (pinned sha256 == `c5038332` blob, confirmed):
- `experiments/cointegration_large_liquid.json`  (pinned `a411825…`)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`  (pinned `c657c3a…`)
- `experiments/e037_portfolio.json`  (pinned `dcaeb79…`)
- `experiments/e042_lead_config_confirmatory.json`  (pinned `fa06eeb…`)
- `experiments/pairs_large_liquid.json`  (pinned `5ab3999…`)

Verified this session: `c5038332` is an ancestor of HEAD and
`git diff --name-only c5038332 HEAD -- experiments/` is exactly those 5 files,
so restoring them fully recovers the baseline.

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is).
2. Provision deps: `python3 -m pip install -r requirements.txt`
   (numpy/pandas are NOT importable in a fresh session).
3. Reproduce the failure: `SEED=42 python3 scripts/check_golden_baseline.py`
   → expect FAIL on the 5 files above.
4. Recover the pinned blobs: `git checkout c5038332 -- experiments/`
   (only those 5 files differ; `c5038332` blobs match the pinned sha256 exactly).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
6. Show the diff for the 5 files and **commit the recovery only if the user explicitly asks.**
7. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS (35 inputs).
8. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).
9. Optional, only if deps are provisioned and the user wants full proof:
   `SEED=42 python3 run_all_verification.py --extended` and confirm E041/E042
   tangency-QP drift stays closed **without re-pinning**.

## Do NOT do this

- **Do NOT manufacture another handoff refresh as a substitute for work.** This
  repo is in an E652–E780 runaway handoff-refresh loop: ~9,731 of ~10,275 tracked
  files (~94.7%) are `handoff`-named artifacts. Writing yet another refresh entry
  (an "E781") is the loop, not the deliverable. The deliverable is recovering the
  5 goldens above.
- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code
  change that alters a published number, recorded in `ledger/RESEARCH_LEDGER.md`
  first (E050 precedent).
- **Never commit verification output.** If a run is interrupted, restore with
  `SEED=42 python3 run_all_verification.py --restore-only` or
  `git checkout c5038332 -- experiments/` (plain `git checkout -- experiments/`
  restores whatever HEAD holds — the contaminated state here).
- **Never leave a verification run half-finished.** Always `SEED=42`.
- **Commit only on explicit user request.**

## Context

Research phase complete (E001–E043); surviving validated strategies are in
`ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107
files, SHA-256 pinned in `ledger/golden_baseline.json`). This contamination is the
same class of incident recorded in AGENTS.md.

*Created at user request: "Leave a timestamped clear initial task message for the
next agentic work session in a durable handoff."*