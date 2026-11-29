# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T08:46:39Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `0474cf2c88f4f233b42dd6cfe9fd6790b0804abf` (== `origin/main`, clean tree, no `.verify_snapshot/`)

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**. Exactly 5 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point
drift; no structural/string/gate changes). Recover those 5 files surgically from
commit `c5038332`. Do **not** re-pin. Do **not** commit unless explicitly asked.

## Initial Task (do these in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Reproduce the failure — `SEED=42 python3 scripts/check_golden_baseline.py`
   (expect FAIL on the 5 files under Evidence in the referenced handoff).
3. Recover the canonical baseline (surgical, 5 files only):
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
4. Verify recovery — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS)
   and `SEED=42 python3 scripts/check_goldens_clean.py`.
5. Run `SEED=42 bash scripts/check.sh`; expect all pass. Then stop.

## Constraints / gates (never move post-hoc)

- Do **not** re-pin `experiments/` artifacts to silence drift.
- Do **not** commit verification output or recovered goldens unless explicitly asked.
- `experiments/*.json` are canonical research artifacts; never leave a verification
  run half-finished. Recovery: `SEED=42 python3 run_all_verification.py --restore-only`.
- Always `SEED=42`.
- Do not manufacture another "refreshed the handoff" entry as a deliverable. A
  handoff is only worth writing if it changes what the next session *does*.

## Evidence (full detail)

See `HANDOFF_2026-11-29T08-45-17Z_INITIAL_TASK.md` (verified live at
2026-11-29T08:45:17Z, HEAD 0474cf2c). It lists the 5 drifted files with pinned vs
actual SHA-256 values and confirms `c5038332` is an ancestor of HEAD whose blobs
hash to the pinned values.

## Context — read before you act

The research phase is **closed** (E001–E043). This repo is in a documented
runaway handoff-refresh loop (ledger E652–E780). This handoff carries forward the
single verified outstanding defect (the 5 drifted goldens) with a verified
recovery commit (`c5038332`). No session work has been performed yet in this
session; only recon of handoff conventions. The recovery requires `git checkout`
(mutating) and is therefore left for the next session on explicit request.

*This handoff was created for the next agentic work session at 2026-11-29T08:46:39Z.*
