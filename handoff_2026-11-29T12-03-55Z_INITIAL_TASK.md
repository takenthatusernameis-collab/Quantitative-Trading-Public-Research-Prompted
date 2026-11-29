# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T12:03:55Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `d675569a` (== `origin/main`, `0 0` ahead/behind)
**Snapshot state:** no `.verify_snapshot/` (no live/interrupted verification run)

## TL;DR — the one real task

Previous handoff (2026-11-29T04:37:12Z) documented 5 contaminated golden artifacts
at HEAD differing from `ledger/golden_baseline.json`. The recovery commit `c5038332`
holds the correct pinned blobs. The current HEAD (`d675569a`) is a Kilo checkpoint
commit — verify whether the 5 files were recovered or remain contaminated.

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff).
2. Check golden baseline status: `SEED=42 python3 scripts/check_golden_baseline.py`
   - If PASS (all 107 match): baseline is clean; proceed to step 6.
   - If FAIL on the 5 files listed in prior handoff: recover with `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
3. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
4. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS.
5. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).
6. Run quick verification: `SEED=42 python3 run_all_verification.py` → expect PASS (~8 min).

## Key Constraints (do not violate)

- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code change that alters a published number, and that change must be recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- **Never commit verification output.** If a run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout <pinned-commit> -- experiments/`; plain `git checkout -- experiments/` restores whatever HEAD holds).
- **Never leave a verification run half-finished.**
- Always `SEED=42`.
- **Commit only on explicit user request.**

## Context

Research phase complete (E001–E043); surviving validated strategies are in
`ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107 files,
SHA-256 pinned in `ledger/golden_baseline.json`).

*Created at user request: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."*