# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T04:41:31Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `092c70d0` (checkpoint; parent `67d6f138` == `origin/main`)

## TL;DR — the one real task (still OUTSTANDING)

HEAD carries a contaminated golden baseline: 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. The drift is pure
floating-point noise — no structural/string/gate changes. Recover the 5 files
from commit `c5038332`; do **NOT** re-pin.

Verified at handoff time (2026-11-29T04:41:31Z):
- `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL** on exactly these 5 files.
- `.verify_snapshot/` is **absent** (no live/interrupted verification run).
- `c5038332` is an **ancestor of HEAD**, and `git show c5038332:experiments/<file> | sha256sum`
  reproduces the pinned SHA-256 for all 5 files (re-checked this session).

The 5 drifted artifacts (pinned SHA-256 == `c5038332` blob):
- `experiments/cointegration_large_liquid.json`  (a411825282341678…)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`  (c657c3afc38ac162…)
- `experiments/e037_portfolio.json`  (dcaeb797e1125b74…)
- `experiments/e042_lead_config_confirmatory.json`  (fa06eeb8403d34cb…)
- `experiments/pairs_large_liquid.json`  (5ab39998fc4b317d…)

## Initial Task

1. Confirm no active verification run: `.verify_snapshot/` absent (verified absent at handoff time).
2. Provision deps: `python3 -m pip install -r requirements.txt`.
3. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files above).
4. Recover: `git checkout c5038332 -- experiments/` (only those 5 files differ; `c5038332` is an ancestor of HEAD and its blobs match the pinned baseline).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
6. Surface diff; commit recovery **only** if the user explicitly asks.
7. `SEED=42 python3 scripts/check_data_coverage.py` (expect PASS).
8. `SEED=42 bash scripts/check.sh` (fast convention-robustness + template validation).

## Key Constraints

- Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Always `SEED=42`. Recovery source `c5038332` (ancestor of HEAD, blobs match pinned).
- If `scripts/check.sh` reports a golden mismatch, fix it **before** committing — a checkpoint commit that captures verification output silently replaces the canonical baseline (see AGENTS.md; prior incidents reverted in `05b5353`, `026d109`, `34396a9`).
- Commit only on explicit user request.

*Created at user request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). Supersedes `handoff_2026-11-29T04-40-52Z_INITIAL_TASK.md` (same task, HEAD advanced to `092c70d0`).*