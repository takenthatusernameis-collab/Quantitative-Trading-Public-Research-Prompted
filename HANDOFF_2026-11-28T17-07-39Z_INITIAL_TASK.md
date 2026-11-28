# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-11-28T17:07:39Z
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `4213e4bde147d446b6874f3a70ed9cb989eaae94`
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## TL;DR — the one real task

**Verify the golden baseline recovery completed successfully.** The previous handoff identified 5 contaminated artifacts at HEAD differing from `ledger/golden_baseline.json`. Recovery action was:

```bash
git checkout c5038332 -- \
  experiments/cointegration_large_liquid.json \
  experiments/dollar_neutral_lowbeta_large_liquid.json \
  experiments/e037_portfolio.json \
  experiments/e042_lead_config_confirmatory.json \
  experiments/pairs_large_liquid.json
```

**Now run the verification gates to confirm clean state:**

```bash
SEED=42 python3 scripts/check_golden_baseline.py   # expect: ALL 107 PINNED GOLDEN ARTIFACTS MATCH
SEED=42 bash scripts/check.sh                        # full convention + integrity gate
```

## Key Constraints (do not violate)
- **Never re-pin to silence drift.** Re-pin only for a *deliberate* code change that alters a published number, and record it in `ledger/RESEARCH_LEDGER.md` first (see the E050 precedent).
- **Never commit verification output** and **never leave a verification run half-finished** (the suite overwrites `experiments/*.json` and restores afterward).
- Always `SEED=42`. If deps are missing: `python3 -m pip install -r requirements.txt`.
- Do **not** `git checkout -- experiments/` blindly: HEAD already holds the captured run, so restore the pinned artifact from `c5038332` as above.
- Commit only on explicit user approval.

## Current State
- Research phase complete (E001–E043); survivors in `ledger/RESEARCH_LEDGER.md`.
- Working tree is otherwise clean except an untracked `.pyc` build artifact (`src/__pycache__/cache_keys.cpython-312.pyc`) — ignore it.

*This handoff was created for the next agentic work session.*
