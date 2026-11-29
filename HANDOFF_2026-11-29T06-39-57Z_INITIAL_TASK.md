# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T06-39-57Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main`

## TL;DR — the one real task

No new task was requested beyond this handoff. The previous session's handoff
(HANDOFF_2026-11-29T06-38-17Z_INITIAL_TASK.md) documents an outstanding defect:
HEAD carries a contaminated golden baseline — exactly 5 artifacts under
`experiments/` differ from `ledger/golden_baseline.json` (pure floating-point
drift, no structural/string/gate changes). Recover them surgically from commit
`c5038332` (an ancestor of HEAD whose blobs hash to the pinned SHA-256 values):

- experiments/cointegration_large_liquid.json → a411825282341678492dc6c27fc3081d98eaeb22adc0e8b206846265ca4120e2
- experiments/dollar_neutral_lowbeta_large_liquid.json → c657c3afc38ac16207245ed54b52e1b79c62f6f9d7f78d94351d9f04d38b2aa3
- experiments/e037_portfolio.json → dcaeb797e1125b743c3a8b1b9c531c5df7e64064f1fb8977930f283d2d7adde7
- experiments/e042_lead_config_confirmatory.json → fa06eeb8403d34cbd931d35ba04d70c9ecf9d12972c9546fe142d79f3c901921
- experiments/pairs_large_liquid.json → 5ab39998fc4b317da911ee314e01ac41af64b8f901c2fa4f5205d22cf64ac95d

Recovery: `git checkout c5038332 -- experiments/<file>` (5 files only).
Verify: `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS),
then `SEED=42 python3 scripts/check_goldens_clean.py` and
`SEED=42 bash scripts/check.sh` (expect all pass).

## Constraints / gates (never move post-hoc)

- Do **not** re-pin `experiments/` artifacts to silence drift. Re-pinning only
  via `check_golden_baseline.py --update` after a deliberate code change
  recorded in `ledger/RESEARCH_LEDGER.md` (E050 precedent).
- Do **not** commit verification output or recovered goldens unless explicitly asked.
- Never leave `run_all_verification.py` half-finished; it backs up and restores
  `experiments/`. Recovery if interrupted:
  `SEED=42 python3 run_all_verification.py --restore-only`.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Do not manufacture another "refreshed the handoff" entry as a deliverable;
  only write a handoff if it changes what the next session does.

*This handoff was created for the next agentic work session at 2026-11-29T06-39-57Z.*
