# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T00:46:46Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `aa3172fb26a36d2f4557cbe886b9c4705c7749e7` (== `origin/main`)

## Verified state at handoff time

- HEAD == origin/main == `aa3172fb26a36d2f4557cbe886b9c4705c7749e7`.
- Working tree clean of tracked changes in `experiments/ data/ ledger/ src/ scripts/`
  (only the ignored `src/__pycache__/cache_keys.cpython-312.pyc` differs).
- No `.verify_snapshot/` directory — no interrupted verification run to recover.
- **Environment caveat:** `numpy`/`pandas` are NOT importable right now
  (`ModuleNotFoundError: No module named 'numpy'`). Run
  `python3 -m pip install -r requirements.txt` before any driver / verification step.
- **Outstanding defect:** `SEED=42 python3 scripts/check_golden_baseline.py` FAILS —
  5 pinned artifacts differ from `ledger/golden_baseline.json` (the canonical
  baseline was replaced outside a deliberate update). This recovery is still PENDING.

## CLEAR INITIAL TASK

**Recover the 5 contaminated golden baseline artifacts from commit `c5038332`
(do NOT re-pin).** The SHA-256 of all five files at `c5038332` matches the pinned
baseline in `ledger/golden_baseline.json` exactly (verified this session), so
`c5038332` is the correct authoritative source:

- `experiments/cointegration_large_liquid.json`      → `a411825…c4120e2`
- `experiments/dollar_neutral_lowbeta_large_liquid.json` → `c657c3a…d38b2aa3`
- `experiments/e037_portfolio.json`                  → `dcaeb79…d2d7adde7`
- `experiments/e042_lead_config_confirmatory.json`   → `fa06eeb…f3c901921`
- `experiments/pairs_large_liquid.json`              → `5ab3999…22cf64ac95d`

### Steps

1. Provision deps: `python3 -m pip install -r requirements.txt`.
2. Reproduce the failure: `SEED=42 python3 scripts/check_golden_baseline.py`
   (expect the 5-file FAIL above).
3. Restore only those 5 files from the pinned commit:
   `git checkout c5038332 -- experiments/cointegration_large_liquid.json experiments/dollar_neutral_lowbeta_large_liquid.json experiments/e037_portfolio.json experiments/e042_lead_config_confirmatory.json experiments/pairs_large_liquid.json`
4. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS) and
   `SEED=42 python3 scripts/check_goldens_clean.py`.
5. Surface the diff (`git diff --stat experiments/`) to the user.
6. Run `SEED=42 bash scripts/check.sh` (or `make check`) to confirm goldens +
   data coverage + JSON guards are green.
7. **Commit only if the user explicitly asks.** Do not re-pin, do not run the full
   verification suite, and do not modify any other canonical artifact unprompted.

## Key constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recovery of a captured baseline is
  `git checkout <commit> -- experiments/<file>` where `<commit>` is the last one
  whose SHA-256 matches `ledger/golden_baseline.json` (here `c5038332`).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Optimizer answers are validated on the problem's constraints, not solver exit
  status (ledger E049/E050, `tests/test_portfolio_opt.py`).
- Research phase is complete (E001–E043); surviving validated strategies are in
  `ledger/RESEARCH_LEDGER.md`. Do not re-open closed items (E049/E050 optimizer
  determinism; E041/E042 ill-conditioned-QP drift — closed, reproduce 0 diffs).
- CI workflow cannot be created by automated agents; use local `make check/verify/*`.

## Handoff provenance

Supersedes `handoff_2026-11-28T21-46-31Z_INITIAL_TASK.md` (same recovery task,
still pending) and the stale `.handoff.md` (2026-11-28T23:43:38Z, which
incorrectly reported goldens as matching). This file is the authoritative
initial-task message for the next session.

*This handoff was created for the next agentic work session.*