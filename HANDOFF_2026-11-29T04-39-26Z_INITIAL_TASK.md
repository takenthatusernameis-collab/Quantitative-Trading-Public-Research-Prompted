# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T04:39:26Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `5894e675` (== `origin/main`, `0 0` ahead/behind)
**Snapshot state:** no `.verify_snapshot/` (no live or interrupted verification run)

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**: **5 of the 107** pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. The diff is **pure floating-point
drift** — JSON shape and every top-level key are byte-for-byte identical between HEAD and the
recovery commit (no structural / string / gate changes). Recover the 5 files from commit
`c5038332`; **do NOT re-pin.**

The 5 drifted files (pinned sha256 == `c5038332` blob, verified this session):
- `experiments/cointegration_large_liquid.json`  (pinned `a411825…`, actual `33a35b1…`)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`  (pinned `c657c3a…`, actual `d946bdd…`)
- `experiments/e037_portfolio.json`  (pinned `dcaeb79…`, actual `4eedc52…`)
- `experiments/e042_lead_config_confirmatory.json`  (pinned `fa06eeb…`, actual `71c0454…`)
- `experiments/pairs_large_liquid.json`  (pinned `5ab3999…`, actual `07f258d…`)

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff).
2. Provision deps: `python3 -m pip install -r requirements.txt`.
3. Reproduce the failure: `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files above.
4. Recover the pinned blobs: `git checkout c5038332 -- experiments/` (only those 5 files differ; `c5038332` is an ancestor of HEAD and its blobs match the pinned sha256 exactly — verified).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
6. Show the diff for the 5 files and **commit the recovery only if the user explicitly asks.**
7. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS.
8. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).

## Key Constraints (do not violate)

- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code change that alters a published number, and that change must be recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- **Never commit verification output.** If a run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout <pinned-commit> -- experiments/`; plain `git checkout -- experiments/` restores whatever HEAD holds, which is the contaminated state here — use `c5038332`).
- **Never leave a verification run half-finished.**
- Always `SEED=42`.
- **Commit only on explicit user request.**

## Context

Research phase complete (E001–E043); surviving validated strategies are in
`ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107 files,
SHA-256 pinned in `ledger/golden_baseline.json`). This contamination is the same class
of incident recorded in AGENTS.md (commits `d6042b0`/`9f20def`, `1623923`, `701ed78`),
where a checkpoint commit captured verification output and silently replaced the baseline.

## Evidence captured this session (2026-11-29T04:39Z)

- `git rev-parse HEAD` = `5894e6750e94f9a18ff674fc452a3b8f67fa1512`; `main...origin/main` clean (0/0).
- `.verify_snapshot/` absent.
- `SEED=42 python3 scripts/check_golden_baseline.py` → `FAIL 5 pinned artifact(s) differ`.
- `git cat-file -e c5038332^{commit}` → exists; `git merge-base --is-ancestor c5038332 HEAD` → true.
- `git show c5038332:<file> | sha256sum` for all 5 files == the pinned hashes above.
- Structural check HEAD vs `c5038332`: `shape_identical=True`, `topkeys_identical=True` for all 5 files.

*Created at user request: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."*