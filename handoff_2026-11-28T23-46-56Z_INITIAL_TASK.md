# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T23:46:56Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `a2b90a7269b5da2442b1e65338e04a14437885db` (== `origin/main`, `0 0` ahead/behind)

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json` (pure last-digit float drift; no structural, string, or gate-flag changes). **Recover the 5 files from commit `c5038332`; do NOT re-pin.**

The 5 files:
- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

## Initial Task (do these in order, then stop)

Do not re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision environment — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. Reproduce the baseline failure — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files).
4. Recover the canonical baseline (surgical, 5 files):
   ```bash
   git checkout c5038332 -- \
     experiments/cointegration_large_liquid.json \
     experiments/dollar_neutral_lowbeta_large_liquid.json \
     experiments/e037_portfolio.json \
     experiments/e042_lead_config_confirmatory.json \
     experiments/pairs_large_liquid.json
   ```
5. Re-verify the baseline — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. Surface the diff to the user and commit ONLY if asked.
7. Confirm data coverage — `SEED=42 python3 scripts/check_data_coverage.py` (passes, 35 inputs).
8. Fast sanity check — `SEED=42 bash scripts/check.sh` (offline, seconds).

## Real-work task list

1. Fix the baseline (above) and commit the recovery only on explicit user approval.
2. Run real verification — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences) without re-pinning.
3. If the extended run is clean, the research is genuinely done (E001–E043). Say so and stop.
4. Propose (do not execute) a handoff-file cleanup — ~2,700+ root handoff files dominate the tree. Draft a removal plan and surface it for approval.
5. Only if the user explicitly asks for new research: open a new pre-registered experiment (E044+) per project conventions.

## Key Constraints

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Recovery commit: `c5038332` (last known clean baseline; ancestor of HEAD, blobs match pinned).

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
git checkout c5038332 -- experiments/
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 bash scripts/check.sh
```

*This handoff was created for the next agentic work session.*